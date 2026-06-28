# Why the `skip` Function? — x86-64 Stack Alignment in the Fiber Runtime

This note explains a subtle but essential detail in `ch05/c-fibers/src/main.rs`: the
one-instruction `skip` function and the 16-byte stack-alignment rule it exists to satisfy.

It sits right at the intersection of the **System V AMD64 ABI** and the hand-rolled,
`ret`-based control transfer this fiber runtime uses to start a new green thread.

---

## 1. The ABI rule

The System V AMD64 ABI (§3.2.2, *"The Stack Frame"*) states:

> the value `(%rsp + 8)` is always a multiple of 16 ... when control is transferred to
> the function entry point.

Equivalently:

> **At the moment a `call` executes, `%rsp` must be 16-byte aligned (`rsp % 16 == 0`).**
> The `call` then pushes an 8-byte return address, so on entry to the callee
> `rsp % 16 == 8`.

Every function the compiler emits is built assuming it inherits exactly this state.

### Why does the hardware care?

Because the compiler, trusting that guarantee, freely emits SSE/AVX instructions such as
`movaps` / `movdqa` to spill 16-byte-aligned locals onto the stack. Those instructions
**fault** (`#GP` → `SIGSEGV` / `SIGBUS`) on a misaligned memory operand.

Something as innocent as `println!` reaches deep into formatting / libc code that uses
these aligned moves. **macOS enforces this strictly**; on Linux you may get lucky for a
while, but a misaligned stack is still Undefined Behavior.

### What does "spill 16-byte-aligned locals onto the stack" actually mean?

This phrase is easy to misread, so it's worth unpacking carefully — especially because
"spill" sounds like it might mean *copying arguments onto the stack before a call*. It does
**not**. Spilling has nothing to do with passing arguments to a callee.

#### "Spill" is a register-allocation term, not an argument-passing term

The CPU has only a finite number of registers (16 general-purpose registers, plus 16
XMM/YMM vector registers on x86-64). A function frequently has more *live values* — values
it still needs — than can fit in registers at one time. When the compiler's register
allocator runs out of room, it must temporarily park some value in memory and reload it
later. That memory is the function's **own stack frame**, and the act of writing the value
out is called a **spill** (a store); reading it back later is a **reload**.

So a "spilled local" is simply one of *this* function's own variables or temporaries that
could not stay resident in a register and got stashed on the stack. It is an internal,
private affair of a single function — entirely distinct from the ABI's argument-passing
area.

> **Two different stack regions, two different purposes — don't conflate them:**
>
> - **Argument area (caller-managed).** The *caller* writes values that the *callee* will
>   read as its parameters, following the ABI's calling convention. This is a
>   *cross-function* hand-off.
> - **Spill slots (callee-private).** A function stashes *its own* registers here when it
>   runs out of them, then reloads them later. Nobody else ever reads these slots. This is
>   *intra-function* bookkeeping.
>
> The alignment fault we care about comes from the **second** kind.

#### Why vector registers turn this into an *alignment* problem

For an ordinary `u64` local, a spill is just `mov [rsp+off], rax`. The plain `mov`
instruction tolerates any alignment, so a misaligned slot costs at most a little
performance — never a crash.

The danger arrives with the **128-bit XMM** registers (and their 256-bit YMM extensions).
These appear far more often than you might guess: `f64`/`f32` arithmetic, `memcpy` /
`memset` of structs, `core::fmt` formatting, and any explicit SIMD all route through them.
When the compiler spills one of *those* registers, it prefers the **aligned** store/load
forms:

- `movaps` / `movapd` / `movdqa` — *move **a**ligned* packed values. These **require** their
  memory operand to be 16-byte aligned, or the CPU raises `#GP` (which the OS delivers as
  `SIGSEGV` / `SIGBUS`).
- By contrast, `movups` / `movdqu` — *move **u**naligned* — would work at any address, but
  the compiler does not always choose them, because the aligned forms can be faster and it
  has *statically proven* (it believes) that the slot is aligned.

Here is the exact chain that ties this back to the `skip` / alignment story. (Read it
carefully — the subtlety is in step 2, and it is *not* "spill at a fixed offset from the
entry `rsp`": the entry `rsp` is deliberately **not** 16-aligned, so that would never work.)

1. The ABI promises every function: on entry `rsp % 16 == 8` — equivalently, `rsp + 8` is
   16-byte aligned. Note that this means the *entry* `rsp` itself is **8 off** a 16-byte
   boundary, on purpose (it is the `call`'s pushed return address that "uses up" that 8).
2. The compiler therefore does **not** index spill slots off the raw entry `rsp`. Its
   prologue first establishes a **known 16-aligned base**, and only then places spill slots
   at 16-aligned offsets from *that* base. The most common way — exactly what the real
   capture below does — is `push rbp; mov rbp, rsp`: the `push` moves `rsp` from
   `% 16 == 8` to `% 16 == 0`, so `rbp` lands on a 16-byte boundary, and a slot such as
   `[rbp - 0x20]` (a multiple-of-16 displacement) is therefore 16-aligned too. (An
   alternative prologue emits `sub rsp, N` with `N` chosen to round `rsp` *down* to a 16
   boundary, then indexes `[rsp + k]`.) Either way, **the realignment arithmetic is computed
   assuming the entry guarantee `rsp % 16 == 8` holds** — that is the load-bearing
   assumption.
3. If the function is entered with the *wrong* alignment (say `rsp % 16 == 0` instead of
   `8`), that prologue arithmetic is thrown off by exactly 8 bytes. After `push rbp` you now
   have `rbp % 16 == 8`, so `[rbp - 0x20]` sits 8 bytes off a 16-byte boundary, and the
   first `movaps` to it **faults**.

That is precisely the failure mode `skip` exists to prevent: if `guard` were entered
misaligned, the first vector spill inside `t_return` — or anywhere down the `println!`
path — could trip a `movaps` on a misaligned address and crash the program.

#### What `guard` actually compiles to

It is worth checking reality rather than trusting a hand-drawn sketch. Here is the **real**
release disassembly of `guard` from this project, captured with
`cargo asm --release --bin c-fibers "c_fibers::guard"` on
`rustc 1.98.0-nightly`, x86-64 macOS (Intel syntax, lightly trimmed):

```asm
c_fibers::guard:
    mov  rax, qword ptr [rip + c_fibers::RUNTIME.0]
    mov  rdi, qword ptr [rax + 24]
    test rdi, rdi
    je   LBB7_3
    mov  rsi, qword ptr [rax + 16]
    cmp  rdi, rsi
    jae  LBB7_2
    mov  rcx, qword ptr [rax + 8]
    imul rdx, rdi, 88
    mov  byte ptr [rcx + rdx + 80], 0     ; thread.state = Available
    mov  rdi, rax
    jmp  <c_fibers::Runtime>::t_yield      ; tail-call into the scheduler
LBB7_3:
    ret
LBB7_2:
    ...                                    ; bounds-check panic path
```

Note what this **does not** contain: there is no `sub rsp, N`, no XMM register, and no
`movaps` at all. `guard` is simple enough that the optimizer keeps everything in registers
and *tail-calls* `t_yield` (`jmp`, not `call`), so it never builds a stack frame of its own.
That is an honest and slightly humbling result — the misalignment bug does **not** detonate
inside `guard`'s own body.

So where does the alignment guarantee actually get *consumed*? Further down the call chain.
`guard` jumps into `t_yield`, which (when a fiber runs the user closure) ultimately reaches
`println!` and the `core::fmt` / `libsystem` formatting machinery. *That* code is full of
aligned vector spills. On this small macOS binary those functions are linked dynamically, so
they don't even appear in `objdump` of `c-fibers` — but they run, and they assume the
16-byte alignment that the entire `f → skip → guard` chain was arranged to preserve. A
single misaligned entry corrupts the alignment for everything reached afterwards.

#### A real `movaps` stack spill, captured end-to-end

Because `guard` itself happens not to spill, here is a minimal function — compiled with the
**same** `rustc 1.98.0-nightly` toolchain, `opt-level = 2`, x86-64 — that *forces* the exact
pattern we have been describing. A 128-bit SSE vector `v` is kept live across an opaque
(non-inlined) call:

```rust
use std::arch::x86_64::*;

#[inline(never)]
fn opaque() { std::hint::black_box(()); }

pub unsafe fn spill_demo(p: *const f32, q: *mut f32) {
    let v = _mm_loadu_ps(p);              // 128-bit vector, live across the call
    opaque();                             // clobbers caller-saved XMM regs
    _mm_storeu_ps(q, _mm_add_ps(v, v));   // v still needed -> must be reloaded
}
```

Its real `objdump -d` output (Intel syntax):

```asm
_spill_demo:
    push   rbp
    mov    rbp, rsp
    push   rbx
    sub    rsp, 0x18
    mov    rbx, rsi
    movups xmm0, xmmword ptr [rdi]          ; UNALIGNED load from caller's pointer
    movaps xmmword ptr [rbp - 0x20], xmm0   ; <-- SPILL: ALIGNED 16-byte store to stack
    call   opaque                           ; opaque call clobbers caller-saved XMM
    movaps xmm0, xmmword ptr [rbp - 0x20]   ; <-- RELOAD: ALIGNED 16-byte load from stack
    addps  xmm0, xmm0
    movups xmmword ptr [rbx], xmm0          ; UNALIGNED store to caller's pointer
    add    rsp, 0x18
    pop    rbx
    pop    rbp
    ret
```

This single capture demonstrates the whole argument:

- **`movups` vs `movaps` side by side.** The compiler uses the *unaligned* `movups` for the
  caller-supplied pointers `[rdi]` and `[rbx]` (it cannot assume those are aligned), but the
  *aligned* `movaps` for the spill slot `[rbp - 0x20]`. It chose `movaps` precisely because
  it has **proven** that slot is 16-byte aligned.
- **Why the slot is aligned — and how that depends on entry alignment.** On entry the ABI
  guarantees `rsp % 16 == 8`. Then `push rbp` makes `rsp % 16 == 0`, and `mov rbp, rsp` gives
  `rbp % 16 == 0`. Therefore `rbp - 0x20` (i.e. `rbp - 32`) is also 16-aligned, and the
  `movaps` is safe.
- **What goes wrong on misaligned entry.** If this function were entered with `rsp % 16 == 0`
  instead of `8` — exactly the bug that omitting `skip` would cause for `guard` — then after
  `push rbp` we would have `rbp % 16 == 8`, so `rbp - 0x20` would be `8`-off a 16-byte
  boundary. The very first `movaps` (the spill store) would then fault with `#GP` →
  `SIGSEGV`/`SIGBUS`.

That is the failure mode `skip` exists to prevent: keep every function entry at the ABI's
`rsp % 16 == 8`, and aligned spills like this one stay valid all the way down the call chain.

> **Insight**
> The 16-byte rule isn't arbitrary ceremony — it's the contract that lets compilers use
> aligned vector instructions without re-checking alignment at runtime. In this runtime
> we don't *call* `f` and `guard` normally; we forge their stack frames by hand, so **we**
> now owe the ABI the exact alignment a real `call` would have produced.

---

## 2. The key mechanic: here, `ret` *is* the "call"

This runtime never uses `call` to enter `f` (the user's closure) or `guard` (the cleanup
function). It enters them by leaving their addresses on the stack and letting a `ret` pop
them into `rip`.

Recall what `ret` does: it reads `[rsp]` into `rip` and adds 8 to `rsp`. So in the
specific situation this runtime engineers — where a function's address has been placed at
the slot that `rsp` currently points to (the top of the stack), and we then execute a
`ret` to jump into it — the following holds:

> **(For `ret`-based entry only.)** If a function's address sits at stack slot `S`, and we
> reach that function by executing `ret` while `rsp == S`, then the function begins
> executing with `rsp = S + 8`.

A few caveats so this rule isn't over-generalized:

- This is **not** how a normally `call`-ed function is entered. A real `call` *pushes* an
  8-byte return address below whatever is already on the stack, then jumps; the callee's
  own address was never on the stack at all. The `S + 8` reasoning describes *only* the
  hand-rolled "jump by `ret`-ing into an address we parked at the top of the stack" trick.
- It assumes `S` is exactly where `rsp` points when the `ret` fires (i.e. the address is at
  the *current* top of stack), which is precisely how `switch` and each subsequent `ret`
  are arranged in this runtime.

For that entry to be ABI-correct we need `(S + 8) % 16 == 8`, which means:

> **A function's address must be stored at a 16-byte-aligned slot `S`
> in order to be entered with correct alignment.**

---

## 3. The stack layout produced by `spawn`

From `spawn` in `ch05/c-fibers/src/main.rs`:

```rust
let s_ptr = available.stack.as_mut_ptr().offset(size as isize);
let s_ptr = (s_ptr as usize & !15) as *mut u8;            // align top DOWN to 16 bytes
std::ptr::write(s_ptr.offset(-16) as *mut u64, guard as u64);
std::ptr::write(s_ptr.offset(-24) as *mut u64, skip  as u64);
std::ptr::write(s_ptr.offset(-32) as *mut u64, f     as u64);
available.ctx.rsp = s_ptr.offset(-32) as u64;            // start by "returning" into f
```

Let `A` be the aligned top (`s_ptr & !15`), so `A % 16 == 0`. The three writes lay out the
stack like this (the stack grows **downward**, toward lower addresses):

```
   address     content     A-offset     aligned slot?
   ───────────────────────────────────────────────────────────
   A - 16      guard        -16          A-16 % 16 == 0   ✓ 16-aligned
   A - 24      skip         -24          A-24 % 16 == 8   ✗ NOT aligned
   A - 32      f            -32          A-32 % 16 == 0   ✓ 16-aligned
   ───────────────────────────────────────────────────────────
   ctx.rsp = A - 32   ──►  first ret jumps into f
```

---

## 4. Tracing control flow and `rsp`

Following the chain from the scheduler's `switch` (which ends in `ret`) through the user
closure and into cleanup. We track the value of `rsp` **at each function's entry point**:

| Step | What runs | `ret` pops slot | `rsp` on entry | `rsp % 16` | Correct? |
|------|-----------|-----------------|----------------|-----------|----------|
| `switch` ends with `ret` | enters **`f`**     | `[A-32]` = f     | `A - 24` | **8** | ✓ |
| `f` finishes (`ret`)     | enters **`skip`**  | `[A-24]` = skip  | `A - 16` | 0     | (skip doesn't care) |
| `skip` is just `ret`     | enters **`guard`** | `[A-16]` = guard | `A - 8`  | **8** | ✓ |

Both `f` and `guard` are entered with `rsp % 16 == 8` — **exactly as if they had been
reached by a real `call`.**

(Arithmetic reminder: since `A % 16 == 0`, we have `(A-24) % 16 == 8`, `(A-16) % 16 == 0`,
and `(A-8) % 16 == 8`.)

---

## 5. Why `skip` is unavoidable

Here is the crux of the whole trick:

1. **`f` must live at a 16-aligned slot** (`A-32`) so it is entered correctly.
2. But `f`'s *return address* is the slot **immediately above it**, at `A-24` — and
   `A-24` is **8 bytes off** a 16-byte boundary, so it is **never aligned**.
3. When `f` does its own `ret`, it pops `A-24` and enters whatever lives there with
   `rsp = A-16` (`% 16 == 0`) — the **wrong** alignment for a function entry.

So we face a dilemma:

- We **cannot** put `guard` directly at `A-24`, because then `guard` would be entered
  misaligned (`rsp % 16 == 0`), and its first SSE-using code (e.g. anything reaching
  `println!`) could fault.
- We **cannot** leave `A-24` empty, because `f`'s `ret` *will* consume it as a return
  address — garbage there means a jump into the void.

`skip` resolves **both** problems at once:

```rust
#[unsafe(naked)]
unsafe extern "C" fn skip() {
    naked_asm!("ret")
}
```

It is a one-instruction trampoline that occupies the unavoidable misaligned slot `A-24`.
It is *entered* misaligned, but that is **harmless** precisely because it touches no
aligned stack data — it immediately `ret`s, popping the next slot `A-16` (the aligned one
holding `guard`) and forwarding control to `guard` with `rsp` bumped back to the proper
`% 16 == 8`.

> **Insight**
> Reframed cleanly: `f` and `guard` each need a 16-aligned slot to be entered correctly,
> but the natural `ret`-chain `f → guard` passes **through** the slot between them, which
> is structurally never aligned. `skip` is the harmless filler for that in-between slot —
> a do-nothing `ret` that needs no alignment guarantee of its own, yet realigns the stack
> for `guard`. It "absorbs" one 8-byte misalignment step.

---

## 6. What `guard` is for (the payoff)

```rust
fn guard() {
    unsafe {
        let rt_ptr = RUNTIME as *mut Runtime;
        (*rt_ptr).t_return();   // mark this fiber Available and yield to the scheduler
    };
}
```

The whole chain is:

```
scheduler ──(switch ret)──► f ──(f ret)──► skip ──(skip ret)──► guard ──► t_return ──► scheduler
```

The scheduler `ret`s into `f`; when the user closure `f` finishes and returns, it `ret`s
"up" into `skip → guard`, which cleanly retires the fiber instead of returning into
nonsense and crashing. **`skip` is the tiny alignment shim that makes that two-hop return
ABI-legal.**

### How to convince yourself

If you deleted `skip` and stored `guard` at `A-24` with `f` at `A-32`, `guard` would be
entered at `rsp = A-16` (`% 16 == 0`). On macOS the first SSE-using code inside the
`t_return` / `println!` path would fault — which is exactly the class of bug this trick
exists to prevent.

---

## TL;DR

- The ABI requires `rsp % 16 == 0` at a `call`, i.e. `rsp % 16 == 8` on function entry, so
  that compiler-emitted aligned SSE/AVX instructions don't fault.
- This runtime enters functions via `ret`, not `call`; a function stored at slot `S` is
  entered with `rsp = S + 8`, so its address must sit at a **16-aligned slot**.
- `f` and `guard` both occupy 16-aligned slots. The slot *between* them (`f`'s return
  address) is structurally **un**aligned.
- `skip` (`ret`) fills that in-between slot: it forwards `f`'s return to `guard` while
  re-aligning the stack, requiring no alignment guarantee for itself.

## References

- System V Application Binary Interface, AMD64 Architecture Processor Supplement,
  §3.2.2 *The Stack Frame*.
- *Asynchronous Programming in Rust* (Packt), Chapter 5 — Creating Our Own Fibers.
