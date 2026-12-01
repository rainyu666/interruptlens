# comprehension-024

is_isr is explicitly unused. The controller busy feature is configured in dcd_init, while the descriptor stores have no local software guard. The hardware feature alone does not establish CPU ISR exclusion or atomic publication; those guarantees need a hardware contract and caller context.

Missing information: Hardware semantics of USBHS_INT_BUSY_EN and caller synchronization.

Evidence: `src/portable/wch/dcd_ch32_usbhs.c`, lines 145–161; `src/portable/wch/dcd_ch32_usbhs.c`, lines 346–372.

## Reference Facts

```yaml
- fact_id: f1
  subject: dcd_edpt_xfer
  relation: READS
  object: is_isr for a runtime guard
  certainty: derived
  conditions: []
  negated: true
- fact_id: f2
  subject: dcd_edpt_xfer:descriptor stores
  relation: GUARDED_BY
  object: local software critical section
  certainty: derived
  conditions: []
  negated: true
- fact_id: f3
  subject: USBHS_INT_BUSY_EN
  relation: GUARDED_BY
  object: documented CPU interrupt-exclusion guarantee
  certainty: unknown
  conditions: []
  negated: false
```
