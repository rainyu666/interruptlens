# protection-016

**Status: `unknown`.**

The access follows calls to `dcd_int_disable()` and `dcd_int_enable()`. The supplied material gives neither their implementations nor contracts for their effects on interrupt masking, so the mask state at the access is unknown.

Evidence from the supplied material: `src/portable/st/stm32_fsdev/dcd_stm32_fsdev.c`, lines 610, 622, 625.
