# protection-042

## Question

At drivers/serial/uart_mcux_lpuart.c:534, is the access to data->async.rx_dma_params.buf in async_evt_rx_buf_release protected against TARGET_IRQn? Explain the effective mask state and relevant conditions; use unknown when the supplied evidence cannot establish the state.

## Access Site

- File: `drivers/serial/uart_mcux_lpuart.c`
- Function: `async_evt_rx_buf_release`
- Line in the supplied material: 534
- Expression: `data->async.rx_dma_params.buf`
- Target interrupt: `TARGET_IRQn`

Given constants: `{"TARGET_IRQn": 23}`.

Helper calls assumed to return normally and preserve interrupt mask state: `async_user_callback`.

## Source Material

### `drivers/serial/uart_mcux_lpuart.c`

The excerpt starts at line 525 in the supplied material. Blank lines within the code are preserved. Controlled insertions may shift line numbers relative to upstream. Cite the line numbers in this question.

```c
static void async_evt_rx_buf_release(const struct device *dev)
{
 struct mcux_lpuart_data *data = (struct mcux_lpuart_data *)dev->data;
 unsigned int key;
 uint8_t *released_buf;

 /* Snapshot the buffer pointer atomically for the event payload. */
 key = irq_lock();
board_service();
 released_buf = data->async.rx_dma_params.buf;
 irq_unlock(key);

 struct uart_event evt = {
  .type = UART_RX_BUF_RELEASED,
  .data.rx_buf.buf = released_buf,
 };

 async_user_callback(dev, &evt);

 /*
	 * Clear RX state, but avoid clobbering a new buffer if RX was restarted or
	 * swapped concurrently.
	 */
 key = irq_lock();
 if (data->async.rx_dma_params.buf == released_buf) {
  data->async.rx_dma_params.buf = NULL;
  data->async.rx_dma_params.buf_len = 0U;
  data->async.rx_dma_params.offset = 0U;
  data->async.rx_dma_params.counter = 0U;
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
  question_id: protection-042
  project: zephyr
  commit: ca10f7fc7a5b5b1129823cfc57506e81bb109743
  question: At drivers/serial/uart_mcux_lpuart.c:534, is the access to data->async.rx_dma_params.buf
    in async_evt_rx_buf_release protected against TARGET_IRQn? Explain the effective
    mask state and relevant conditions; use unknown when the supplied evidence cannot
    establish the state.
  query:
    file: drivers/serial/uart_mcux_lpuart.c
    line: 534
    expression: data->async.rx_dma_params.buf
    entry: async_evt_rx_buf_release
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
    - async_user_callback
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
- file: drivers/serial/uart_mcux_lpuart.c
  source_path: sources/zephyr/drivers/serial/uart_mcux_lpuart.c
  source_sha256: 3964abac6c7b4f4637243eb14e6b5c729d34a73488cd1550ac3f15748275dd6f
  start_line: 525
  end_line: 556
  prefix_blank_lines: 524
  suffix_blank_lines: 1309
  code_added_newline: false
  sha256: 0ae85cbb7eee1c1a27cac3f088d06f77f895c74ca8a5e5d9fadff1e4274422c4
-->
