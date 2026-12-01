# comprehension-027

dcd_edpt_xfer initializes xfer->buffer, total_len and actual_len through get_td; handle_out_end_isr advances buffer and actual_len on an accepted OUT completion. dma_request ORs dma_pending; dma_dispatch_isr reads pending requests and clears the selected one. RMW does not imply an atomic instruction.

Evidence: `src/portable/nordic/nrf5x/dcd_nrf5x.c`, lines 166–169; `src/portable/nordic/nrf5x/dcd_nrf5x.c`, lines 567–571; `src/portable/nordic/nrf5x/dcd_nrf5x.c`, lines 906–928; `src/portable/nordic/nrf5x/dcd_nrf5x.c`, lines 189–192; `src/portable/nordic/nrf5x/dcd_nrf5x.c`, lines 205–245.

## Reference Facts

```yaml
- fact_id: f1
  subject: dcd_edpt_xfer
  relation: WRITES
  object: _dcd.xfer[epnum][dir].buffer
  certainty: observed
  conditions: []
  negated: false
- fact_id: f2
  subject: dcd_edpt_xfer
  relation: WRITES
  object: _dcd.xfer[epnum][dir].actual_len
  certainty: observed
  conditions: []
  negated: false
- fact_id: f3
  subject: handle_out_end_isr
  relation: RMW
  object: _dcd.xfer[epnum][TUSB_DIR_OUT].actual_len
  certainty: observed
  conditions:
  - accepted matching OUT completion
  negated: false
- fact_id: f4
  subject: dma_request
  relation: RMW
  object: _dcd.dma_pending
  certainty: observed
  conditions: []
  negated: false
- fact_id: f5
  subject: dma_dispatch_isr
  relation: RMW
  object: _dcd.dma_pending
  certainty: observed
  conditions: []
  negated: false
```
