# protection-046

**Status: `unknown`.**

The access follows a call to `usbd_spin_lock(false)`. The supplied material gives neither its implementation nor a contract for its effect on masking the target IRQ, so protection at the access is unknown.

Evidence from the supplied material: `src/portable/synopsys/dwc2/dcd_dwc2.c`, lines 607, 608.
