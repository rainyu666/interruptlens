# comprehension-025

The wrapper calls dcd_int_handler. A transfer interrupt with an IN token reaches update_in(...,false). Invalid descriptors return; if total_len exceeds queued_len it queues another packet, otherwise it clears valid and calls dcd_event_xfer_complete(...,true). The true argument identifies ISR context; task delivery beyond that API is outside this bundle.

Evidence: `hw/bsp/ch32v30x/family.c`, lines 66–72; `src/portable/wch/dcd_ch32_usbhs.c`, lines 395–397; `src/portable/wch/dcd_ch32_usbhs.c`, lines 437–447; `src/portable/wch/dcd_ch32_usbhs.c`, lines 86–102.

## Reference Facts

```yaml
- fact_id: f1
  subject: USBHS_IRQHandler
  relation: CALLS
  object: dcd_int_handler
  certainty: observed
  conditions: []
  negated: false
- fact_id: f2
  subject: dcd_int_handler
  relation: CALLS
  object: update_in
  certainty: observed
  conditions:
  - transfer interrupt and IN token
  negated: false
- fact_id: f3
  subject: update_in
  relation: CALLS
  object: queue_in_packet
  certainty: observed
  conditions:
  - valid && total_len > queued_len; force=false
  negated: false
- fact_id: f4
  subject: update_in
  relation: CALLS
  object: dcd_event_xfer_complete
  certainty: observed
  conditions:
  - valid && total_len <= queued_len; force=false
  negated: false
```
