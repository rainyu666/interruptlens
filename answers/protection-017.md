# protection-017

**Status: `protected`.**

Before the access, `__disable_irq()` sets PRIMASK to 1. PRIMASK remains set at the access, so the target interrupt is masked.

Evidence from the supplied material: `src/portable/st/stm32_fsdev/dcd_stm32_fsdev.c`, lines 610, 622, 625, 626.
