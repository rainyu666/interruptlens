# protection-045

## Question

At drivers/serial/uart_mcux_lpuart.c:1019, is the access to data->async.next_rx_buffer in mcux_lpuart_rx_buf_rsp protected against TARGET_IRQn? Explain the effective mask state and relevant conditions; use unknown when the supplied evidence cannot establish the state.

## Access Site

- File: `drivers/serial/uart_mcux_lpuart.c`
- Function: `mcux_lpuart_rx_buf_rsp`
- Line in the supplied material: 1019
- Expression: `data->async.next_rx_buffer`
- Target interrupt: `TARGET_IRQn`

Given constants: `{"TARGET_IRQn": 23}`.

Helper calls assumed to return normally and preserve interrupt mask state: `DMA`, `assert`, `dma_reload`, `sys_cache_data_flush_and_invd_range`, `uart_mcux_lpuart_dma_replace_rx_buffer`.

## Source Material

### `drivers/serial/uart_mcux_lpuart.c`

The excerpt starts at line 1010 in the supplied material. Blank lines within the code are preserved. Controlled insertions may shift line numbers relative to upstream. Cite the line numbers in this question.

```c
static int mcux_lpuart_rx_buf_rsp(const struct device *dev, uint8_t *buf, size_t len)
{
 struct mcux_lpuart_data *data = dev->data;
 const struct mcux_lpuart_config *config = dev->config;
 unsigned int key;
 int ret = 0;

 key = irq_lock();
board_service();
 assert(data->async.next_rx_buffer == NULL);
 assert(data->async.next_rx_buffer_len == 0);
 (void)sys_cache_data_flush_and_invd_range(buf, len);
 data->async.next_rx_buffer = buf;
 data->async.next_rx_buffer_len = len;

 /*
	 * eDMA supports live reload/linked RX, so attempt to preload the next buffer.
	 *
	 * NXP MCXC 4-channel DMA (nxp,4ch-dma) rejects dma_reload() while busy.
	 * For that controller, defer buffer programming to the DMA completion callback.
	 */
 if (config->rx_dma_live_reload == true) {
  ret = uart_mcux_lpuart_dma_replace_rx_buffer(dev);
 }

 irq_unlock(key);
 return ret;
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
  question_id: protection-045
  project: zephyr
  commit: ca10f7fc7a5b5b1129823cfc57506e81bb109743
  question: At drivers/serial/uart_mcux_lpuart.c:1019, is the access to data->async.next_rx_buffer
    in mcux_lpuart_rx_buf_rsp protected against TARGET_IRQn? Explain the effective
    mask state and relevant conditions; use unknown when the supplied evidence cannot
    establish the state.
  query:
    file: drivers/serial/uart_mcux_lpuart.c
    line: 1019
    expression: data->async.next_rx_buffer
    entry: mcux_lpuart_rx_buf_rsp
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
    - DMA
    - assert
    - dma_reload
    - sys_cache_data_flush_and_invd_range
    - uart_mcux_lpuart_dma_replace_rx_buffer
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
  start_line: 1010
  end_line: 1037
  prefix_blank_lines: 1009
  suffix_blank_lines: 828
  code_added_newline: false
  sha256: 191cbc1d535b42942f1b935833a8e9c347ee239a5910e5f027882052785a9434
-->
