# protection-003

## Question

At cpu/stm32/periph/timer.c:292, is the access to dev(tim)->CR1 in timer_start protected against TARGET_IRQn? Explain the effective mask state and relevant conditions; use unknown when the supplied evidence cannot establish the state.

## Access Site

- File: `cpu/stm32/periph/timer.c`
- Function: `timer_start`
- Line in the supplied material: 292
- Expression: `dev(tim)->CR1`
- Target interrupt: `TARGET_IRQn`

Given constants: `{"TARGET_IRQn": 23}`.

Helper calls assumed to return normally and preserve interrupt mask state: `dev`.

## Source Material

### `cpu/stm32/periph/timer.c`

The excerpt starts at line 288 in the supplied material. Blank lines within the code are preserved. Controlled insertions may shift line numbers relative to upstream. Cite the line numbers in this question.

```c
void timer_start(tim_t tim)
{
    unsigned irqstate = irq_disable();
board_service();
    dev(tim)->CR1 |= TIM_CR1_CEN;
    irq_restore(irqstate);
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
  question_id: protection-003
  project: riot
  commit: 3043486c9b9c5a60a7abdf8d5e906b8f0bf5c776
  question: At cpu/stm32/periph/timer.c:292, is the access to dev(tim)->CR1 in timer_start
    protected against TARGET_IRQn? Explain the effective mask state and relevant conditions;
    use unknown when the supplied evidence cannot establish the state.
  query:
    file: cpu/stm32/periph/timer.c
    line: 292
    expression: dev(tim)->CR1
    entry: timer_start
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
    - dev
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
- file: cpu/stm32/periph/timer.c
  source_path: sources/riot/cpu/stm32/periph/timer.c
  source_sha256: 95e252f0706148cc28c3912dc9d7ea78467289b78ece1f7afca5534cda348b87
  start_line: 288
  end_line: 294
  prefix_blank_lines: 287
  suffix_blank_lines: 77
  code_added_newline: false
  sha256: 268def1c4c22ea006b8a6acd82680af44619db122151e72dc80b7fc4af8c08e6
-->
