# protection-010

**Status: `exposed`.**

The assignment occurs before `irq_lock()`. No effective mask is active on entry under the stated assumptions, so the target interrupt is unmasked at the access.

Evidence from the supplied material: `drivers/serial/uart_nrfx_uart.c`, lines 828.
