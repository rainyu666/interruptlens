# protection-022

**Status: `protected`.**

Before the access, `irq_disable()` sets PRIMASK to 1. The mask is restored after the access, so the access is protected.

Evidence from the supplied material: `cpu/nrf5x_common/periph/timer.c`, lines 202, 203.
