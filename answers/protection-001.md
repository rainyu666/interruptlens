# protection-001

**Status: `protected`.**

Before the access, `irq_disable()` sets PRIMASK to 1. The mask is restored after the access, so the access is protected.

Evidence from the supplied material: `cpu/stm32/periph/timer.c`, lines 290, 291.
