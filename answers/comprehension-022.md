# comprehension-022

dcd_edpt_xfer sets buffer, total_len, queued_len=0 and valid=true. update_out increments queued_len and clears valid when complete; update_in/queue_in_packet also consume and update descriptors. The ISR reaches those helpers conditionally, so the field operations should not be attributed to direct statements in the wrapper.

Evidence: `src/portable/wch/dcd_ch32_usbhs.c`, lines 20–30; `src/portable/wch/dcd_ch32_usbhs.c`, lines 346–369; `src/portable/wch/dcd_ch32_usbhs.c`, lines 105–125; `src/portable/wch/dcd_ch32_usbhs.c`, lines 424–447.

## Reference Facts

```yaml
- fact_id: f1
  subject: dcd_edpt_xfer
  relation: WRITES
  object: xfer_status[ep_num][dir].buffer
  certainty: observed
  conditions: []
  negated: false
- fact_id: f2
  subject: dcd_edpt_xfer
  relation: WRITES
  object: xfer_status[ep_num][dir].queued_len
  certainty: observed
  conditions: []
  negated: false
- fact_id: f3
  subject: dcd_edpt_xfer
  relation: WRITES
  object: xfer_status[ep_num][dir].valid
  certainty: observed
  conditions: []
  negated: false
- fact_id: f4
  subject: update_out
  relation: RMW
  object: xfer_status[ep_num][TUSB_DIR_OUT].queued_len
  certainty: observed
  conditions: []
  negated: false
- fact_id: f5
  subject: update_out
  relation: WRITES
  object: xfer_status[ep_num][TUSB_DIR_OUT].valid
  certainty: observed
  conditions:
  - completion or short packet
  negated: false
```
