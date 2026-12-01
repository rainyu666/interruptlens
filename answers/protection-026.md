# protection-026

**Status: `exposed`.**

Before the access, `__enable_irq()` clears PRIMASK. Under the stated assumptions, BASEPRI is 0 and the target IRQ is enabled in the NVIC, so the target interrupt is unmasked at the access.

Evidence from the supplied material: `cpu/sam0_common/periph/uart.c`, lines 409, 423, 424.
