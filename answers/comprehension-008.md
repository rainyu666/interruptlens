# comprehension-008

New maskable PORT1 entry is excluded between dint and eint, which surround port polarity and interrupt-enable updates. Earlier initialization and the later enabled=1 store lie outside that interval. The conclusion excludes neither nonmaskable events nor arbitrary external hardware activity.

Evidence: `arch/platform/z1/dev/adxl345.c`, lines 243–253; `arch/platform/z1/dev/adxl345.h`, lines 189–193; `arch/platform/z1/dev/adxl345.c`, lines 329–339.

## Reference Facts

```yaml
- fact_id: f1
  subject: port1_isr
  relation: PREEMPTS
  object: accm_init:dint-to-eint interval
  certainty: derived
  conditions:
  - stated single-core maskable-interrupt contract
  negated: true
- fact_id: f2
  subject: accm_init:ADXL345_IE update
  relation: GUARDED_BY
  object: dint/eint interval
  certainty: derived
  conditions: []
  negated: false
- fact_id: f3
  subject: accm_init:enabled=1
  relation: GUARDED_BY
  object: dint/eint interval
  certainty: derived
  conditions: []
  negated: true
```
