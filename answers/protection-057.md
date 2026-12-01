# protection-057

**Status: `unknown`.**

The access follows a call to `board_service()`. The supplied material gives neither its implementation nor a contract for its effects on interrupt masking. The call could change PRIMASK, BASEPRI, or the target IRQ’s NVIC enable state. Determining the mask state at the access requires the implementation or an effect contract for the call.

Evidence from the supplied material: `drivers/timer/nrf_rtc_timer.c`, lines 128, 134, 139, 663, 664, 665.
