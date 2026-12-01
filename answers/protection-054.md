# protection-054

**Status: `unknown`.**

The access follows a call to `board_service()`. The supplied material gives neither its implementation nor a contract for its effects on interrupt masking. The call could change PRIMASK, BASEPRI, or the target IRQ’s NVIC enable state. Determining the mask state at the access requires the implementation or an effect contract for the call.

Evidence from the supplied material: `drivers/serial/uart_mcux_flexcomm.c`, lines 514, 522, 528, 536, 537.
