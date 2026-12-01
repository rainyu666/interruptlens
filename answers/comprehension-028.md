# comprehension-028

The no-OS lock disables USBD_IRQn on the outermost non-ISR acquisition, and the final unlock enables it. Exclusion lasts only while that IRQ remains disabled: tusb_hal_nrf_power_event can independently enable it on a READY path when tud_inited() is true. Thus exclusion across the entire lock interval additionally requires that no other context re-enable the IRQ or disrupt the lock state. The bundle does not establish that runtime condition. Other IRQs, DMA and pre-lock accesses are not excluded.

Missing information: Whether an independent power/SoftDevice event or caller can re-enable USBD_IRQn or alter lock state while foreground holds the lock.

Evidence: `src/portable/nordic/nrf5x/dcd_nrf5x.c`, lines 546–565; `src/portable/nordic/nrf5x/dcd_nrf5x.c`, lines 593–599; `src/osal/osal_none.h`, lines 47–48; `src/osal/osal_none.h`, lines 58–76; `src/osal/osal.h`, lines 35–38; `src/device/usbd.c`, lines 396–396; `src/device/usbd.c`, lines 1551–1564; `src/portable/nordic/nrf5x/dcd_nrf5x.c`, lines 337–345; `src/portable/nordic/nrf5x/dcd_nrf5x.c`, lines 1169–1175; `src/portable/nordic/nrf5x/dcd_nrf5x.c`, lines 1222–1230; `hw/bsp/nrf/family.c`, lines 146–154.

## Reference Facts

```yaml
- fact_id: f1
  subject: USBD_IRQHandler
  relation: PREEMPTS
  object: dcd_edpt_xfer locked interval
  certainty: derived
  conditions:
  - foreground/non-USBD-ISR call
  - CFG_TUSB_OS=OPT_OS_NONE
  - successful IRQ masking under the stated single-core contract
  - no other context re-enables USBD_IRQn or disrupts lock state before the matching
    unlock
  negated: true
- fact_id: f2
  subject: dcd_int_disable
  relation: DISABLES
  object: USBD_IRQn
  certainty: observed
  conditions: []
  negated: false
- fact_id: f3
  subject: tusb_hal_nrf_power_event
  relation: ENABLES
  object: USBD_IRQn
  certainty: observed
  conditions:
  - USB_EVT_READY path reaches the enable statement and tud_inited() is true
  negated: false
- fact_id: f4
  subject: USBD_IRQHandler
  relation: PREEMPTS
  object: entire dcd_edpt_xfer lock interval without additional assumptions
  certainty: unknown
  conditions: []
  negated: false
```
