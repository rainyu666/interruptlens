# protection-044

**Status: `protected`.**

The earlier `irq_lock()` masks the target interrupt through BASEPRI. `__enable_irq()` clears only PRIMASK and leaves BASEPRI unchanged. The threshold of 64 still blocks the target interrupt at priority 128.

Evidence from the supplied material: `drivers/serial/uart_mcux_lpuart.c`, lines 1017, 1018, 1019.
