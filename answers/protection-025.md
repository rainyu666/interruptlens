# protection-025

**Status: `protected`.**

Before the access, `irq_disable()` sets PRIMASK to 1. The mask is restored after the access, so the access is protected.

Evidence from the supplied material: `cpu/sam0_common/periph/uart.c`, lines 409, 423.
