# protection-048

**Status: `unknown`.**

The access follows a call to `board_service()`. The supplied material gives neither its implementation nor a contract for its effects on interrupt masking. The call could change PRIMASK, BASEPRI, or the target IRQ’s NVIC enable state. Determining the mask state at the access requires the implementation or an effect contract for the call.

Evidence from the supplied material: `src/portable/synopsys/dwc2/dcd_dwc2.c`, lines 607, 608, 609.
