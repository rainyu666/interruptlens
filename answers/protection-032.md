# protection-032

**Status: `protected`.**

Before the access, `__disable_irq()` sets PRIMASK to 1. PRIMASK remains set at the access, so the target interrupt is masked.

Evidence from the supplied material: `cpu/cc2538/periph/uart.c`, lines 258, 262, 268, 269, 270.
