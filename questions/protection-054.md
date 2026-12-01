# protection-054

## Question

Under the supplied contracts and conditional on reaching drivers/serial/uart_mcux_flexcomm.c:537, determine mask protection of data->tx_data.xfer_buf against TARGET_IRQn.

## Access Site

- File: `drivers/serial/uart_mcux_flexcomm.c`
- Function: `mcux_flexcomm_uart_tx`
- Line in the supplied material: 537
- Expression: `data->tx_data.xfer_buf`
- Target interrupt: `TARGET_IRQn`

Given constants: `{"TARGET_IRQn": 23}`.

Helper calls assumed to return normally and preserve interrupt mask state: `K_USEC`, `USART_EnableTxDMA`, `dma_config`, `dma_get_status`, `dma_start`, `empty`, `k_work_schedule`.

## Source Material

### `drivers/serial/uart_mcux_flexcomm.c`

The excerpt starts at line 503 in the supplied material. Blank lines within the code are preserved. Controlled insertions may shift line numbers relative to upstream. Cite the line numbers in this question.

```c
static int mcux_flexcomm_uart_tx(const struct device *dev, const uint8_t *buf,
     size_t len, int32_t timeout)
{
 const struct mcux_flexcomm_config *config = dev->config;
 struct mcux_flexcomm_data *data = dev->data;
 int ret = 0;

 if (config->tx_dma.dev == NULL) {
  return -ENODEV;
 }

 unsigned int key = irq_lock();

 /* Getting DMA status to tell if channel is busy or not set up */
 struct dma_status status;

 ret = dma_get_status(config->tx_dma.dev, config->tx_dma.channel, &status);

 if (ret < 0) {
  irq_unlock(key);
  return ret;
 }

 /* There is an ongoing transfer */
 if (status.busy) {
  irq_unlock(key);
  return -EBUSY;
 }

 /* Disable TX DMA requests for uart while setting up */
 USART_EnableTxDMA(config->base, false);

 /* Set up the dma channel/transfer */
board_service();
 data->tx_data.xfer_buf = buf;
 data->tx_data.xfer_len = len;
 data->tx_data.active_block.source_address = (uint32_t)buf;
 data->tx_data.active_block.dest_address = (uint32_t) &config->base->FIFOWR;
 data->tx_data.active_block.dest_addr_adj = DMA_ADDR_ADJ_NO_CHANGE;
 data->tx_data.active_block.block_size = len;
 data->tx_data.active_block.next_block = NULL;

 ret = dma_config(config->tx_dma.dev, config->tx_dma.channel,
    (struct dma_config *) &config->tx_dma.cfg);
 if (ret) {
  irq_unlock(key);
  return ret;
 }

 /* Enable interrupt for when TX fifo is empty (all data transmitted) */
 config->base->FIFOINTENSET |= USART_FIFOINTENSET_TXLVL_MASK;

 /* Enable TX DMA requests */
 USART_EnableTxDMA(config->base, true);

 /* Do not allow the system to suspend until the transmission has completed */




 /* Trigger the DMA to start transfer */
 ret = dma_start(config->tx_dma.dev, config->tx_dma.channel);
 if (ret) {
  irq_unlock(key);



 return ret;
 }

 /* Schedule a TX abort for @param timeout */
 if (timeout != SYS_FOREVER_US) {
  k_work_schedule(&data->tx_data.timeout_work, K_USEC(timeout));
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
  question_id: protection-054
  project: zephyr
  commit: ca10f7fc7a5b5b1129823cfc57506e81bb109743
  question: Under the supplied contracts and conditional on reaching drivers/serial/uart_mcux_flexcomm.c:537,
    determine mask protection of data->tx_data.xfer_buf against TARGET_IRQn.
  query:
    file: drivers/serial/uart_mcux_flexcomm.c
    line: 537
    expression: data->tx_data.xfer_buf
    entry: mcux_flexcomm_uart_tx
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
    - K_USEC
    - USART_EnableTxDMA
    - dma_config
    - dma_get_status
    - dma_start
    - empty
    - k_work_schedule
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
    assume_access_reachable: true
materials:
- file: drivers/serial/uart_mcux_flexcomm.c
  source_path: sources/zephyr/drivers/serial/uart_mcux_flexcomm.c
  source_sha256: e528ebf403763dfa67d2a9c589fdceae7db77395b9f01b8007e27ecefb2b7b96
  start_line: 503
  end_line: 581
  prefix_blank_lines: 502
  suffix_blank_lines: 919
  code_added_newline: false
  sha256: 9d5fc69fe1640078ca8259ef13866cf4307ad844a94d01b77a2cae6ef32761f3
-->
