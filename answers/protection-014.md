# protection-014

**Status: `protected`.**

The earlier `irq_lock()` masks the target interrupt through BASEPRI. `__enable_irq()` clears only PRIMASK and leaves BASEPRI unchanged. The threshold of 64 still blocks the target interrupt at priority 128.

Evidence from the supplied material: `drivers/serial/uart_stm32.c`, lines 1559, 1561, 1562.
