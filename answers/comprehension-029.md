# comprehension-029

The assertion precedes lock acquisition and is outside its lexical scope. The later descriptor writes and dma_request are inside the lock; the superseded-EP0 path unlocks before returning. Effective USBD-entry exclusion additionally requires the IRQ to remain disabled, because the READY power-event path can independently enable it. Lexical enclosure alone does not prove runtime exclusion.

Missing information: Runtime execution/ordering of independent IRQ-enable paths; lexical lock enclosure does not establish their absence.

Evidence: `src/portable/nordic/nrf5x/dcd_nrf5x.c`, lines 555–571; `src/portable/nordic/nrf5x/dcd_nrf5x.c`, lines 573–599; `src/osal/osal_none.h`, lines 58–76; `src/device/usbd.c`, lines 396–396; `src/device/usbd.c`, lines 1551–1564; `src/portable/nordic/nrf5x/dcd_nrf5x.c`, lines 337–345; `src/portable/nordic/nrf5x/dcd_nrf5x.c`, lines 1169–1175; `src/portable/nordic/nrf5x/dcd_nrf5x.c`, lines 1222–1230.

## Reference Facts

```yaml
- fact_id: f1
  subject: dcd_edpt_xfer:TU_ASSERT(!xfer->started)
  relation: GUARDED_BY
  object: usbd_spin_lock interval
  certainty: derived
  conditions: []
  negated: true
- fact_id: f2
  subject: dcd_edpt_xfer:descriptor writes and dma_request
  relation: GUARDED_BY
  object: usbd_spin_lock interval
  certainty: derived
  conditions:
  - foreground no-OS call; no other context re-enables USBD_IRQn or disrupts lock
    state
  negated: false
- fact_id: f3
  subject: dcd_edpt_xfer:superseded EP0 return
  relation: CALLS
  object: usbd_spin_unlock
  certainty: observed
  conditions: []
  negated: false
- fact_id: f4
  subject: tusb_hal_nrf_power_event
  relation: ENABLES
  object: USBD_IRQn
  certainty: observed
  conditions:
  - USB_EVT_READY path reaches the enable statement and tud_inited() is true
  negated: false
```
