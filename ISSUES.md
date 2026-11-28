# Open issues

## Faulting PCC reported for a malformed compartment call

**Where:** `src/Properties.v`, `CallFault` (in `SwitcherProperty`).

**Problem.** A malformed cross-compartment call (bad `csp`, `ra` that is not a
return sentry, or bad `t1`) is treated as a fault in the caller and handed to
the caller's error handler. The handler should be told where the fault
happened, but nothing in the machine state records the call site:

- A call step produces only the new PCC, register file and interrupt status;
  `Ev_Call` records the new PCC, not the old one.
- `mepcc` is written only when an exception is raised.
- The only trace of the caller's position is the return sentry the call
  instruction writes into the link register. That is unreliable here: the
  caller may not have linked into `ra` at all (the bad-`ra` fault), and on a
  tail call `ra` is the caller's own return address (the switcher's
  after-call sentry, or a return into the caller's caller), not the call site.

**Current choice.** `CallFault` reports the switcher's call entry
(`pcc st_init`, i.e. `CompartmentCallPCC`) as the faulting PCC: where the
fault is detected, not where the caller made the call.

**Possible fix.** Have the ISA record the PCC a call instruction jumps from
(in thread state, as an exception records `mepcc`), and report that. This
also gives the switcher a trustworthy record of the caller that does not
depend on `ra`.

## Calls and returns need to be reworked again

**Where:** `src/Spec.v`, `WfCallSentryInst` and `WfRetSentryInst`; the
switcher's call and return contracts in `src/Properties.v`.

**Problem.** The call and return instructions are not symmetric, and the
switcher contracts lean on conventions the ISA does not enforce:

- A call through an unsealed capability is a plain jump (interrupt status
  unchanged), but a return through an unsealed capability always traps: a
  return needs a return sentry to know which interrupt status to install.
- The ISA lets a call link into any register, or none, so `ra` at the
  switcher's entry is whatever the caller left there. The switcher has to
  check it, and tail calls depend on passing `ra` on unchanged.
- Nothing records the call site (see the faulting-PCC issue above).

These should be reworked together.

## The exception path's register spill must be thread-local

**Where:** `src/Spec.v`, `exceptionState`; the switcher's exception path
(`ExceptionHandlerOk` in `src/Properties.v`).

**Background.** Taking an exception leaves the interrupt status unchanged
(`exceptionState` keeps it). This is intended: an exception is synchronous
and is handled synchronously, so there is no need to turn interrupts off
while taking one. As a result, a thread switch (`Step_SwitchThreads`) can
happen partway through the switcher's exception path.

**The point of conflict.** That is safe only if everything the exception
path saves while it runs is private to the thread. In particular, wherever
the switcher puts the register spill must be local to the thread (for
example, in the thread's own trusted stack or stack), not in state shared
with other threads. Otherwise another thread running in between could
overwrite it. The exception-entry notes in `src/Properties.v` already
observe that the current path clobbers `mtdc` and the trusted stack's
register spill context.

**Consequence.** Lifting the thread-local switcher contracts to the machine
(`TODO (proofs)` in `src/Properties.v`) relies on this: the exception path
may be interleaved with other threads, so its saved state must be
thread-local for the thread-local contract to carry over.

**Options.** Make the exception path's spill area thread-local (preferred).
Turning interrupts off when taking an exception would also remove the
conflict, but it is not needed and should not be done.
