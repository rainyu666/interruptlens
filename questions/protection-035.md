# protection-035

## Question

At drivers/serial/uart_sam0.c:987, is the access to dev_data->tx_buf in uart_sam0_tx protected against TARGET_IRQn? Explain the effective mask state and relevant conditions; use unknown when the supplied evidence cannot establish the state.

## Access Site

- File: `drivers/serial/uart_sam0.c`
- Function: `uart_sam0_tx`
- Line in the supplied material: 987
- Expression: `dev_data->tx_buf`
- Target interrupt: `TARGET_IRQn`

Given constants: `{"TARGET_IRQn": 23}`.

Helper calls assumed to return normally and preserve interrupt mask state: `K_USEC`, `dma_reload`, `dma_start`, `k_work_reschedule`.

## Source Material

### `drivers/serial/uart_sam0.c`

The excerpt starts at line 962 in the supplied material. Blank lines within the code are preserved. Controlled insertions may shift line numbers relative to upstream. Cite the line numbers in this question.

```c
static int uart_sam0_tx(const struct device *dev, const uint8_t *buf,
   size_t len,
   int32_t timeout)
{
 struct uart_sam0_dev_data *const dev_data = dev->data;
 const struct uart_sam0_dev_cfg *const cfg = dev->config;
 SercomUsart *regs = cfg->regs;
 int retval;

 if (cfg->tx_dma_channel == 0xFFU) {
  return -ENOTSUP;
 }

 if (len > 0xFFFFU) {
  return -EINVAL;
 }

 unsigned int key = irq_lock();

 if (dev_data->tx_len != 0U) {
  retval = -EBUSY;
  goto err;
 }

irq_unlock(key);
 dev_data->tx_buf = buf;
 dev_data->tx_len = len;

 irq_unlock(key);

 retval = dma_reload(cfg->dma_dev, cfg->tx_dma_channel, (uint32_t)buf,
       (uint32_t)(&(regs->DATA.reg)), len);
 if (retval != 0U) {
  return retval;
 }

 if (timeout != SYS_FOREVER_US) {
  k_work_reschedule(&dev_data->tx_timeout_work,
          K_USEC(timeout));
 }

 return dma_start(cfg->dma_dev, cfg->tx_dma_channel);
err:
 irq_unlock(key);
 return retval;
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
  question_id: protection-035
  project: zephyr
  commit: ca10f7fc7a5b5b1129823cfc57506e81bb109743
  question: At drivers/serial/uart_sam0.c:987, is the access to dev_data->tx_buf in
    uart_sam0_tx protected against TARGET_IRQn? Explain the effective mask state and
    relevant conditions; use unknown when the supplied evidence cannot establish the
    state.
  query:
    file: drivers/serial/uart_sam0.c
    line: 987
    expression: dev_data->tx_buf
    entry: uart_sam0_tx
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
    - dma_reload
    - dma_start
    - k_work_reschedule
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
- file: drivers/serial/uart_sam0.c
  source_path: sources/zephyr/drivers/serial/uart_sam0.c
  source_sha256: dab4e6486d393d73ff41b4917d6788457d42a07c09e364a372ba49e78b272219
  start_line: 962
  end_line: 1007
  prefix_blank_lines: 961
  suffix_blank_lines: 297
  code_added_newline: false
  sha256: 8c3c66289023744b91ddb3250e7579476ffabd2ff3b9c730c63fd3a23af628d3
-->
