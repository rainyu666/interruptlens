# protection-031

**Status: `exposed`.**

On a path that reaches the access, `irq_restore(state)` restores the unmasked state before the register write. Under the stated assumptions, no other mask blocks the target interrupt, so it can enter.

Evidence from the supplied material: `cpu/cc2538/periph/uart.c`, lines 258, 262, 268, 269.
