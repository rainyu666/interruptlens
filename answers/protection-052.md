# protection-052

**Status: `protected`.**

Before the access, `irq_lock()` masks the target interrupt through BASEPRI. BASEPRI has not been restored at the access. The threshold of 64 blocks the target interrupt at priority 128.

Evidence from the supplied material: `drivers/serial/uart_mcux_flexcomm.c`, lines 514, 522, 528, 536.
