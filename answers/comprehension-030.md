# comprehension-030

The caller arms the descriptor under lock, dma_request adds the request bit, the caller unlocks and pends USBD_IRQn. The device interrupt reaches dcd_int_handler, which calls dma_dispatch_isr last; the dispatcher services a request only when the DMA channel is free, pending is nonzero and the peripheral is enabled. dma_request itself only sets bits.

Evidence: `src/portable/nordic/nrf5x/dcd_nrf5x.c`, lines 189–192; `src/portable/nordic/nrf5x/dcd_nrf5x.c`, lines 593–599; `hw/bsp/nrf/family.c`, lines 111–113; `src/tusb.c`, lines 130–137; `src/portable/nordic/nrf5x/dcd_nrf5x.c`, lines 992–1001; `src/portable/nordic/nrf5x/dcd_nrf5x.c`, lines 205–262.

## Reference Facts

```yaml
- fact_id: f1
  subject: dcd_edpt_xfer
  relation: CALLS
  object: dma_request
  certainty: observed
  conditions: []
  negated: false
- fact_id: f2
  subject: dma_request
  relation: RMW
  object: _dcd.dma_pending
  certainty: observed
  conditions: []
  negated: false
- fact_id: f3
  subject: dcd_edpt_xfer
  relation: CALLS
  object: NVIC_SetPendingIRQ
  certainty: observed
  conditions:
  - req != 0 and !in_usbd_isr
  negated: false
- fact_id: f4
  subject: dcd_int_handler
  relation: CALLS
  object: dma_dispatch_isr
  certainty: observed
  conditions: []
  negated: false
- fact_id: f5
  subject: dma_dispatch_isr
  relation: CALLS
  object: dma_start_in_isr or dma_start_out_isr
  certainty: observed
  conditions:
  - '!dma_running && dma_pending && NRF_USBD->ENABLE; selected request permits dispatch'
  negated: false
```
