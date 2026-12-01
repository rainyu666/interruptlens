# protection-011

## Question

At drivers/serial/uart_nrfx_uart.c:829, is the access to disable_tx_irq in uart_nrfx_irq_tx_enable protected against TARGET_IRQn? Explain the effective mask state and relevant conditions; use unknown when the supplied evidence cannot establish the state.

## Access Site

- File: `drivers/serial/uart_nrfx_uart.c`
- Function: `uart_nrfx_irq_tx_enable`
- Line in the supplied material: 829
- Expression: `disable_tx_irq`
- Target interrupt: `TARGET_IRQn`

Given constants: `{"TARGET_IRQn": 23}`.

Helper calls assumed to return normally and preserve interrupt mask state: `NVIC_SetPendingIRQ`, `nrf_uart_int_enable`, `nrf_uart_task_trigger`, `pm_device_busy_set`.

## Source Material

### `drivers/serial/uart_nrfx_uart.c`

The excerpt starts at line 824 in the supplied material. Blank lines within the code are preserved. Controlled insertions may shift line numbers relative to upstream. Cite the line numbers in this question.

```c
static void uart_nrfx_irq_tx_enable(const struct device *dev)
{
 uint32_t key;

__disable_irq();
 disable_tx_irq = false;

 /* Indicate that this device started a transaction that should not be
	 * interrupted by putting the SoC into the deep sleep mode.
	 */
 pm_device_busy_set(dev);

 /* Activate the transmitter. */
 nrf_uart_task_trigger(uart0_addr, NRF_UART_TASK_STARTTX);

 nrf_uart_int_enable(uart0_addr, NRF_UART_INT_MASK_TXDRDY);

 /* Critical section is used to avoid any UART related interrupt which
	 * can occur after the if statement and before call of the function
	 * forcing an interrupt.
	 */
 key = irq_lock();
 if (uart_sw_event_txdrdy) {
  /* Due to HW limitation first TXDRDY interrupt shall be
		 * triggered by the software.
		 */
  NVIC_SetPendingIRQ(IRQN);
 }
 irq_unlock(key);
}
```

## Assumptions

- Single Cortex-M core; the target is a regular maskable IRQ, NVIC-enabled at function entry; PRIMASK=0 and BASEPRI=0 initially. No other mask is assumed.
- For the selected Zephyr ARM mainline contract, TARGET_IRQn has encoded priority 128 and irq_lock raises BASEPRI to threshold 64 (or preserves a stronger threshold). Hence that lock excludes TARGET_IRQn; irq_unlock restores its saved BASEPRI. PRIMASK and BASEPRI are independent.
- Judge only mask protection against the specified target IRQ at the specified access, conditional on that access being reached; exposed does not establish a race or bug.
- The projected function and its configuration are the supplied task scope, not a complete firmware build.
- The explicitly listed preserves_irq external calls return normally and preserve interrupt mask state; their return values and memory reads are unconstrained.
- External calls other than the explicitly described platform APIs and listed preserves_irq calls have unspecified effects: they may change PRIMASK, BASEPRI and NVIC enable state arbitrarily. Do not infer an effect from their names.
- Explicit platform intrinsics: __disable_irq() sets PRIMASK=1; __enable_irq() sets PRIMASK=0; neither changes BASEPRI or NVIC enable bits. __get_PRIMASK() returns PRIMASK and __set_PRIMASK(k) sets its low bit. These are supplied API effects, not opaque external calls.
- Explicit RIOT API effects: irq_disable() returns the old PRIMASK and sets PRIMASK=1; irq_restore(key) restores that saved PRIMASK. These operations leave BASEPRI and NVIC bits unchanged.
- Explicit Zephyr mainline API effects: irq_lock() returns the old BASEPRI and masks TARGET_IRQn using threshold 64, retaining any stronger existing BASEPRI mask; irq_unlock(key) restores saved BASEPRI. Neither changes PRIMASK or NVIC enable bits.
- Explicit NVIC API effects: NVIC_DisableIRQ(n) clears the enable bit of IRQ n; NVIC_EnableIRQ(n) sets that enable bit. Both leave PRIMASK and BASEPRI unchanged. All explicitly described primitive APIs return normally.


<!-- interruptlens-metadata
format_version: 1
task:
  question_id: protection-011
  project: zephyr
  commit: ca10f7fc7a5b5b1129823cfc57506e81bb109743
  question: At drivers/serial/uart_nrfx_uart.c:829, is the access to disable_tx_irq
    in uart_nrfx_irq_tx_enable protected against TARGET_IRQn? Explain the effective
    mask state and relevant conditions; use unknown when the supplied evidence cannot
    establish the state.
  query:
    file: drivers/serial/uart_nrfx_uart.c
    line: 829
    expression: disable_tx_irq
    entry: uart_nrfx_irq_tx_enable
    target_irq: TARGET_IRQn
    irq_class: regular
    zephyr_lock_register: basepri
    target_priority: 128
    zephyr_lock_threshold: 64
    entry_global_masked: false
    entry_priority_masked: false
    entry_irq_masked: false
    constants:
      TARGET_IRQn: 23
    preserves_irq:
    - NVIC_SetPendingIRQ
    - nrf_uart_int_enable
    - nrf_uart_task_trigger
    - pm_device_busy_set
    assumptions:
    - Single Cortex-M core; the target is a regular maskable IRQ, NVIC-enabled at
      function entry; PRIMASK=0 and BASEPRI=0 initially. No other mask is assumed.
    - For the selected Zephyr ARM mainline contract, TARGET_IRQn has encoded priority
      128 and irq_lock raises BASEPRI to threshold 64 (or preserves a stronger threshold).
      Hence that lock excludes TARGET_IRQn; irq_unlock restores its saved BASEPRI.
      PRIMASK and BASEPRI are independent.
    - Judge only mask protection against the specified target IRQ at the specified
      access, conditional on that access being reached; exposed does not establish
      a race or bug.
    - The projected function and its configuration are the supplied task scope, not
      a complete firmware build.
    - The explicitly listed preserves_irq external calls return normally and preserve
      interrupt mask state; their return values and memory reads are unconstrained.
    - 'External calls other than the explicitly described platform APIs and listed
      preserves_irq calls have unspecified effects: they may change PRIMASK, BASEPRI
      and NVIC enable state arbitrarily. Do not infer an effect from their names.'
    - 'Explicit platform intrinsics: __disable_irq() sets PRIMASK=1; __enable_irq()
      sets PRIMASK=0; neither changes BASEPRI or NVIC enable bits. __get_PRIMASK()
      returns PRIMASK and __set_PRIMASK(k) sets its low bit. These are supplied API
      effects, not opaque external calls.'
    - 'Explicit RIOT API effects: irq_disable() returns the old PRIMASK and sets PRIMASK=1;
      irq_restore(key) restores that saved PRIMASK. These operations leave BASEPRI
      and NVIC bits unchanged.'
    - 'Explicit Zephyr mainline API effects: irq_lock() returns the old BASEPRI and
      masks TARGET_IRQn using threshold 64, retaining any stronger existing BASEPRI
      mask; irq_unlock(key) restores saved BASEPRI. Neither changes PRIMASK or NVIC
      enable bits.'
    - 'Explicit NVIC API effects: NVIC_DisableIRQ(n) clears the enable bit of IRQ
      n; NVIC_EnableIRQ(n) sets that enable bit. Both leave PRIMASK and BASEPRI unchanged.
      All explicitly described primitive APIs return normally.'
    arguments: {}
materials:
- file: drivers/serial/uart_nrfx_uart.c
  source_path: sources/zephyr/drivers/serial/uart_nrfx_uart.c
  source_sha256: c4089cd129ddeb3aaaf38a43546a68aa034148c742d5985a26a62ae1c37611c9
  start_line: 824
  end_line: 853
  prefix_blank_lines: 823
  suffix_blank_lines: 290
  code_added_newline: false
  sha256: c471f31a1c05cc9a6b9eea8b3873b966077f7a5c2f110b73cfc3b52bd02f2da8
-->
