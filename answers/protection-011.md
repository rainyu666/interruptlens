# protection-011

**Status: `protected`.**

Before the access, `__disable_irq()` sets PRIMASK to 1. PRIMASK remains set at the access, so the target interrupt is masked.

Evidence from the supplied material: `drivers/serial/uart_nrfx_uart.c`, lines 828, 829.
