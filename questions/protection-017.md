# protection-017

## Question

At src/portable/st/stm32_fsdev/dcd_stm32_fsdev.c:626, is the access to ep_buf_ptr in dcd_edpt_close_all protected against TARGET_IRQn? Explain the effective mask state and relevant conditions; use unknown when the supplied evidence cannot establish the state.

## Access Site

- File: `src/portable/st/stm32_fsdev/dcd_stm32_fsdev.c`
- Function: `dcd_edpt_close_all`
- Line in the supplied material: 626
- Expression: `ep_buf_ptr`
- Target interrupt: `TARGET_IRQn`

Given constants: `{"TARGET_IRQn": 23}`.

Helper calls assumed to return normally and preserve interrupt mask state: `ep_write`.

## Source Material

### `src/portable/st/stm32_fsdev/dcd_stm32_fsdev.c`

The excerpt starts at line 609 in the supplied material. Blank lines within the code are preserved. Controlled insertions may shift line numbers relative to upstream. Cite the line numbers in this question.

```c
void dcd_edpt_close_all(uint8_t rhport) {
  dcd_int_disable(rhport);

  for (uint32_t i = 1; i < FSDEV_EP_COUNT; i++) {
    // Reset endpoint
    ep_write(i, 0, false);
    // Clear EP allocation status
    ep_alloc_status[i].ep_num = 0xFF;
    ep_alloc_status[i].ep_type = 0xFF;
    ep_alloc_status[i].allocated[0] = false;
    ep_alloc_status[i].allocated[1] = false;
  }

  dcd_int_enable(rhport);

  // Reset PMA allocation
__disable_irq();
  ep_buf_ptr = FSDEV_BTABLE_BASE + 8 * FSDEV_EP_COUNT + 2 * CFG_TUD_ENDPOINT0_SIZE;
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
  question_id: protection-017
  project: tinyusb
  commit: 2b67b130e17192149280c03b113aa968abadd44d
  question: At src/portable/st/stm32_fsdev/dcd_stm32_fsdev.c:626, is the access to
    ep_buf_ptr in dcd_edpt_close_all protected against TARGET_IRQn? Explain the effective
    mask state and relevant conditions; use unknown when the supplied evidence cannot
    establish the state.
  query:
    file: src/portable/st/stm32_fsdev/dcd_stm32_fsdev.c
    line: 626
    expression: ep_buf_ptr
    entry: dcd_edpt_close_all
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
    - ep_write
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
- file: src/portable/st/stm32_fsdev/dcd_stm32_fsdev.c
  source_path: sources/tinyusb/src/portable/st/stm32_fsdev/dcd_stm32_fsdev.c
  source_sha256: f84cd5732d0dadf154bb4ec7393a8e6a234dbf3aa27b1c09e814610c716b6c18
  start_line: 609
  end_line: 627
  prefix_blank_lines: 608
  suffix_blank_lines: 246
  code_added_newline: false
  sha256: 246aca7cd23a24fc161f5ef3d32bfcf0882a95acc0c792f44ae213625d5235c0
-->
