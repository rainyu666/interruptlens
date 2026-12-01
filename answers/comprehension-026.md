# comprehension-026

USBD_IRQHandler calls tusb_int_handler(0,true), which conditionally dispatches to dcd_int_handler for the device role. The named handler is present, but its startup-vector binding is not supplied.

Missing information: Selected MCU startup/vector table is outside the bundle.

Evidence: `hw/bsp/nrf/family.c`, lines 111–114; `src/tusb.c`, lines 130–144.

## Reference Facts

```yaml
- fact_id: f1
  subject: USBD_IRQHandler
  relation: CALLS
  object: tusb_int_handler
  certainty: observed
  conditions: []
  negated: false
- fact_id: f2
  subject: tusb_int_handler
  relation: CALLS
  object: dcd_int_handler
  certainty: observed
  conditions:
  - valid rhport and device role with CFG_TUD_ENABLED
  negated: false
- fact_id: f3
  subject: USBD_IRQHandler
  relation: REGISTERED_AS
  object: USBD_IRQn
  certainty: unknown
  conditions: []
  negated: false
```
