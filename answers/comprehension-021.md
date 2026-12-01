# comprehension-021

USBHS_IRQHandler is a naked wrapper. With the selected device macros its inline assembly loads rhport 0, calls dcd_int_handler and returns with mret. The keep pointer preserves the target for LTO; it is not an extra runtime dispatch. The startup vector is not supplied.

Missing information: Startup vector mapping and selected vendor interrupt configuration.

Evidence: `hw/bsp/ch32v30x/family.c`, lines 59–72; `src/portable/wch/dcd_ch32_usbhs.c`, lines 186–194.

## Reference Facts

```yaml
- fact_id: f1
  subject: USBHS_IRQHandler
  relation: CALLS
  object: dcd_int_handler
  certainty: observed
  conditions:
  - CFG_TUD_ENABLED && CFG_TUD_WCH_USBIP_USBHS
  negated: false
- fact_id: f2
  subject: usbhs_isr_keep
  relation: READS
  object: dcd_int_handler function address
  certainty: observed
  conditions: []
  negated: false
- fact_id: f3
  subject: USBHS_IRQHandler
  relation: REGISTERED_AS
  object: USBHS_IRQn
  certainty: unknown
  conditions: []
  negated: false
```
