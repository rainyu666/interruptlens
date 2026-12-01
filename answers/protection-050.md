# protection-050

**Status: `exposed`.**

Before the access, `irq_restore()` restores the unmasked entry state specified in the question. No other effective mask is active, so the target interrupt can enter.

Evidence from the supplied material: `sys/xtimer/xtimer.c`, lines 77, 79, 80.
