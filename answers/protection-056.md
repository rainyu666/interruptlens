# protection-056

**Status: `exposed`.**

Before the access, `full_int_unlock()` restores the unmasked entry state specified in the question. No other effective mask is active, so the target interrupt can enter.

Evidence from the supplied material: `drivers/timer/nrf_rtc_timer.c`, lines 128, 134, 139, 663, 664, 665.
