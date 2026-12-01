# protection-005

**Status: `exposed`.**

Before the access, `__enable_irq()` clears PRIMASK. Under the stated assumptions, BASEPRI is 0 and the target IRQ is enabled in the NVIC, so the target interrupt is unmasked at the access.

Evidence from the supplied material: `cpu/stm32/periph/timer.c`, lines 139, 154, 155.
