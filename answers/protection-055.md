# protection-055

**Status: `protected`.**

Before the access, `full_int_lock()` calls `irq_lock()` under the given configuration, masking the target interrupt through BASEPRI. BASEPRI has not been restored at the access. The threshold of 64 blocks the target interrupt at priority 128.

Evidence from the supplied material: `drivers/timer/nrf_rtc_timer.c`, lines 126, 128, 134, 139, 663, 664.
