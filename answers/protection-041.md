# protection-041

**Status: `exposed`.**

Before the access, `irq_unlock()` restores the unmasked entry state specified in the question. No other effective mask is active, so the target interrupt can enter.

Evidence from the supplied material: `drivers/serial/uart_mcux_lpuart.c`, lines 532, 533, 534.
