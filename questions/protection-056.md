# protection-056

## Question

Under the supplied contracts and conditional on reaching drivers/timer/nrf_rtc_timer.c:665, determine mask protection of sys_busy against TARGET_IRQn.

## Access Site

- File: `drivers/timer/nrf_rtc_timer.c`
- Function: `z_nrf_rtc_timer_trigger_overflow`
- Line in the supplied material: 665
- Expression: `sys_busy`
- Target interrupt: `TARGET_IRQn`

Given constants: `{"TARGET_IRQn": 23}`.

Helper calls assumed to return normally and preserve interrupt mask state: `counter`, `k_busy_wait`, `nrfy_rtc_task_trigger`, `sys_clock_timeout_handler`, `z_nrf_rtc_timer_read`.

## Source Material

### `drivers/timer/nrf_rtc_timer.c`

The excerpt starts at line 120 in the supplied material. Blank lines within the code are preserved. Controlled insertions may shift line numbers relative to upstream. Cite the line numbers in this question.

```c
static uint32_t full_int_lock(void)
{
 uint32_t mcu_critical_state;

 if (0) {
  mcu_critical_state = __get_PRIMASK();
  __disable_irq();
 } else {
  mcu_critical_state = irq_lock();
 }

 return mcu_critical_state;
}

static void full_int_unlock(uint32_t mcu_critical_state)
{
 if (0) {
  __set_PRIMASK(mcu_critical_state);
 } else {
  irq_unlock(mcu_critical_state);
 }
}































































































































































































































































































































































































































































































































int z_nrf_rtc_timer_trigger_overflow(void)
{
 uint32_t mcu_critical_state;
 int err = 0;

 if (!1 ||
     (0 > 0)) {
  return -ENOTSUP;
 }

 mcu_critical_state = full_int_lock();
full_int_unlock(mcu_critical_state);
 if (sys_busy) {
  err = -EBUSY;
  goto bail;
 }

 if (counter() >= (COUNTER_SPAN - 100)) {
  err = -EAGAIN;
  goto bail;
 }

 nrfy_rtc_task_trigger(RTC, NRF_RTC_TASK_TRIGGER_OVERFLOW);
 k_busy_wait(80);

 uint64_t now = z_nrf_rtc_timer_read();

 if (err == 0) {
  sys_clock_timeout_handler(SYS_CLOCK_CH, now, NULL);
 }
bail:
 full_int_unlock(mcu_critical_state);

 return err;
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
  question_id: protection-056
  project: zephyr
  commit: ca10f7fc7a5b5b1129823cfc57506e81bb109743
  question: Under the supplied contracts and conditional on reaching drivers/timer/nrf_rtc_timer.c:665,
    determine mask protection of sys_busy against TARGET_IRQn.
  query:
    file: drivers/timer/nrf_rtc_timer.c
    line: 665
    expression: sys_busy
    entry: z_nrf_rtc_timer_trigger_overflow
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
    - counter
    - k_busy_wait
    - nrfy_rtc_task_trigger
    - sys_clock_timeout_handler
    - z_nrf_rtc_timer_read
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
- file: drivers/timer/nrf_rtc_timer.c
  source_path: sources/zephyr/drivers/timer/nrf_rtc_timer.c
  source_sha256: 77c3bb72cd69538239acc44d334d969c8233d6af6f80d55ee10b614e60b1741f
  start_line: 120
  end_line: 687
  prefix_blank_lines: 119
  suffix_blank_lines: 125
  code_added_newline: false
  sha256: ac5451eba1a0fc7da94354fe8237593a0e22ba9305f60b29a4980e3c69a9e896
-->
