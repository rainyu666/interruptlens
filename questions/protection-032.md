# protection-032

## Question

At cpu/cc2538/periph/uart.c:270, is the access to uart_config[uart].dev->DR in uart_write protected against TARGET_IRQn? Explain the effective mask state and relevant conditions; use unknown when the supplied evidence cannot establish the state.

## Access Site

- File: `cpu/cc2538/periph/uart.c`
- Function: `uart_write`
- Line in the supplied material: 270
- Expression: `uart_config[uart].dev->DR`
- Target interrupt: `TARGET_IRQn`

Given constants: `{"TARGET_IRQn": 23}`.

Helper calls assumed to return normally and preserve interrupt mask state: `__get_PRIMASK`, `assert`, `irq_is_in`, `send_byte`, `tsrb_add_one`, `tsrb_full`, `tsrb_get_one`.

Given function arguments: `{"uart": 0, "len": 1}`.

## Source Material

### `cpu/cc2538/periph/uart.c`

The excerpt starts at line 213 in the supplied material. Blank lines within the code are preserved. Controlled insertions may shift line numbers relative to upstream. Cite the line numbers in this question.

```c
void uart_write(uart_t uart, const uint8_t *data, size_t len)
{
    assert(uart < UART_NUMOF);

    for (size_t i = 0; i < len; i++) {
        uart_config[uart].dev->cc2538_uart_im.IM |= TXMIS;
        if (irq_is_in() || __get_PRIMASK()) {
            /* if ring buffer is full free up a spot */
            if (tsrb_full(&uart_tx_rb[uart])) {
                send_byte(uart, tsrb_get_one(&uart_tx_rb[uart]));
            }
            /* if FIFO is full write to the buffer */
            if (uart_config[uart].dev->cc2538_uart_fr.FRbits.TXFF) {
                tsrb_add_one(&uart_tx_rb[uart], data[i]);
            }
            /* if tx FIFO is not full then add data to the FIFO */
            else {
                /* if there is already data in the tsrb buffer write that byte */
                int byte = tsrb_get_one(&uart_tx_rb[uart]);
                if (byte >= 0) {
                    uart_config[uart].dev->DR = byte;
                    tsrb_add_one(&uart_tx_rb[uart], data[i]);
                }
                /* If there is not data in the buffer directly write the
                   current byte*/
                else {
                    uart_config[uart].dev->DR = data[i];
                }
            }
        }
        else {
            /* The Tx FIFO will only triggered an interrupt when it gets
               below TXIFLSEL. If there is no data in the FIFO the ISR
               will never trigger, so always write directly to the FIFO
               if its not full to make sure the process is always
               bootstrapped */
            /* If Tx FIFO is full then add to ring buffer */
            if (uart_config[uart].dev->cc2538_uart_fr.FRbits.TXFF) {
                while (tsrb_add_one(&uart_tx_rb[uart], data[i]) < 0) {}
            }
            /* If tx FIFO is not full then add data to the FIFO */
            else {
                /* if there is already data in the tsrb buffer write that byte */
                /* need to disable IRQs in case FIFO gets empty enough
                   to trigger an ISR */
                unsigned state = irq_disable();
                int byte = tsrb_get_one(&uart_tx_rb[uart]);
                if (byte >= 0) {
                    uart_config[uart].dev->DR = byte;
                    irq_restore(state);
                    while (tsrb_add_one(&uart_tx_rb[uart], data[i]) < 0) {}
                }
                /* If there is not data in the buffer directly write the
                   current byte */
                else {
                    irq_restore(state);
__disable_irq();
                    uart_config[uart].dev->DR = data[i];
                }
            }
        }
    }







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
- MODULE_PERIPH_UART_NONBLOCKING=1; analyze uart=0, len=1; hardware state permits the queried FIFO branch.


<!-- interruptlens-metadata
format_version: 1
task:
  question_id: protection-032
  project: riot
  commit: 3043486c9b9c5a60a7abdf8d5e906b8f0bf5c776
  question: At cpu/cc2538/periph/uart.c:270, is the access to uart_config[uart].dev->DR
    in uart_write protected against TARGET_IRQn? Explain the effective mask state
    and relevant conditions; use unknown when the supplied evidence cannot establish
    the state.
  query:
    file: cpu/cc2538/periph/uart.c
    line: 270
    expression: uart_config[uart].dev->DR
    entry: uart_write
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
    - __get_PRIMASK
    - assert
    - irq_is_in
    - send_byte
    - tsrb_add_one
    - tsrb_full
    - tsrb_get_one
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
    - MODULE_PERIPH_UART_NONBLOCKING=1; analyze uart=0, len=1; hardware state permits
      the queried FIFO branch.
    arguments:
      uart: 0
      len: 1
materials:
- file: cpu/cc2538/periph/uart.c
  source_path: sources/riot/cpu/cc2538/periph/uart.c
  source_sha256: fecf5770d90ce1c49e325c985db330c63cffd28014e52817b8d10e1b51603c6a
  start_line: 213
  end_line: 282
  prefix_blank_lines: 212
  suffix_blank_lines: 83
  code_added_newline: false
  sha256: 97556da0c92cb25a9165e9477a2ea6f0a2a7267e90b97b938f4668a3fa00dd2b
-->
