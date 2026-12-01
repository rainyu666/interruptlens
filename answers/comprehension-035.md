# comprehension-035

On the error branch the ISR stores ERROR, may issue a STOP, then gives transfer_complete. The transfer caller waits on that semaphore, checks state, sets retval=-EIO and exits the loop on ERROR, releases mutex and returns retval. Scheduling/notification does not imply that the caller runs before ISR return.

Evidence: `drivers/i2c/i2c_cc32xx.c`, lines 282–302; `drivers/i2c/i2c_cc32xx.c`, lines 172–191.

## Reference Facts

```yaml
- fact_id: f1
  subject: i2c_cc32xx_isr
  relation: WRITES
  object: data->state=I2C_CC32XX_ERROR
  certainty: observed
  conditions:
  - error branch
  negated: false
- fact_id: f2
  subject: i2c_cc32xx_isr
  relation: SIGNALS
  object: data->transfer_complete
  certainty: observed
  conditions:
  - after ERROR store
  negated: false
- fact_id: f3
  subject: i2c_cc32xx_transfer
  relation: WAITS_FOR
  object: data->transfer_complete
  certainty: observed
  conditions: []
  negated: false
- fact_id: f4
  subject: i2c_cc32xx_transfer
  relation: RETURNS
  object: -EIO
  certainty: observed
  conditions:
  - state==I2C_CC32XX_ERROR after wait
  negated: false
```
