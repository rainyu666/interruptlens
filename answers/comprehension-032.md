# comprehension-032

prime_transfer copies msg, writes target_addr, and selects state. The ISR reads state and writes ERROR on error paths. The read/write helpers decrement msg.len and advance msg.buf. These operations are separate from semaphore APIs; prime_transfer does not initialize transfer_complete.

Evidence: `drivers/i2c/i2c_cc32xx.c`, lines 114–146; `drivers/i2c/i2c_cc32xx.c`, lines 194–205; `drivers/i2c/i2c_cc32xx.c`, lines 231–240; `drivers/i2c/i2c_cc32xx.c`, lines 279–288; `drivers/i2c/i2c_cc32xx.c`, lines 310–321.

## Reference Facts

```yaml
- fact_id: f1
  subject: i2c_cc32xx_prime_transfer
  relation: WRITES
  object: data->msg
  certainty: observed
  conditions: []
  negated: false
- fact_id: f2
  subject: i2c_cc32xx_prime_transfer
  relation: WRITES
  object: data->target_addr
  certainty: observed
  conditions: []
  negated: false
- fact_id: f3
  subject: i2c_cc32xx_prime_transfer
  relation: WRITES
  object: data->state
  certainty: observed
  conditions: []
  negated: false
- fact_id: f4
  subject: i2c_cc32xx_isr
  relation: READS
  object: data->state
  certainty: observed
  conditions: []
  negated: false
- fact_id: f5
  subject: i2c_cc32xx_isr
  relation: WRITES
  object: data->state
  certainty: observed
  conditions:
  - error/unanticipated interrupt path
  negated: false
- fact_id: f6
  subject: i2c_cc32xx_isr_handle_write
  relation: RMW
  object: data->msg.len
  certainty: observed
  conditions: []
  negated: false
- fact_id: f7
  subject: i2c_cc32xx_isr_handle_read
  relation: RMW
  object: data->msg.buf
  certainty: observed
  conditions: []
  negated: false
```
