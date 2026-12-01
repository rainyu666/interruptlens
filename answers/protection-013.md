# protection-013

**Status: `protected`.**

Before the access, `irq_lock()` masks the target interrupt through BASEPRI. BASEPRI has not been restored at the access. The threshold of 64 blocks the target interrupt at priority 128.

Evidence from the supplied material: `drivers/serial/uart_stm32.c`, lines 1559, 1561.
