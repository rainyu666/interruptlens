# protection-047

**Status: `protected`.**

Before the access, `__disable_irq()` sets PRIMASK to 1. PRIMASK remains set at the access, so the target interrupt is masked.

Evidence from the supplied material: `src/portable/synopsys/dwc2/dcd_dwc2.c`, lines 607, 608, 609.
