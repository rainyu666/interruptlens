# comprehension-018

## Question

On the successful timer_init path, are cb/arg installed before this call enables the NVIC IRQ, and what priority does it request? Does this prove exclusion during reinitialization?

## Scenario

Analyze RIOT timer 0 channel A, its initial callback installation and one-shot match dispatch.

Platform: ARM-Cortex-M/CC26xx-CC13xx.

## Source Material

### `cpu/cc26xx_cc13xx/periph/timer.c`

The excerpt starts at line 1 in the supplied material. Blank lines within the code are preserved. Controlled insertions may shift line numbers relative to upstream. Cite the line numbers in this question.

```c
/*
 * SPDX-FileCopyrightText: 2016 Leon George
 * SPDX-FileCopyrightText: 2017 HAW Hamburg
 * SPDX-License-Identifier: LGPL-2.1-only
 */

/**
 * @ingroup     cpu_cc26xx_cc13xx
 * @ingroup     drivers_periph_timer
 * @{
 *
 * @file
 * @brief       Low-level timer driver implementation for the CC26x0
 *
                                                   
                                              
 * @}
 */

#include <inttypes.h>
#include <stdio.h>
#include <stdlib.h>

#include "assert.h"
#include "board.h"
#include "cpu.h"
#include "periph_conf.h"
#include "periph/timer.h"

#include "cc26xx_cc13xx_power.h"

#define ENABLE_DEBUG 0
#include "debug.h"

#define LOAD_VALUE              (0xffff)

#define TIMER_A_IRQ_MASK        (0x000000ff)
#define TIMER_B_IRQ_MASK        (0x0000ff00)

#define TIMER_IRQ_PRIO          (1U)

typedef struct {
    uint16_t mask;
    uint16_t flag;
} _isr_cfg_t;

static _isr_cfg_t chn_isr_cfg[] = {
    { .mask = TIMER_A_IRQ_MASK, .flag = GPT_IMR_TAMIM },
    { .mask = TIMER_B_IRQ_MASK, .flag = GPT_IMR_TBMIM }
};

/**
 * @name function prototypes
 * @{
 */
static void irq_handler(tim_t tim, int channel);
/** @} */

/**
 * @brief   Allocate memory for timer interrupt context(s)
 */
static timer_isr_ctx_t isr_ctx[TIMER_NUMOF];

/**
 * @brief   Enable global interrupts for timer channel(s)
 *
 * @param[in] tim   index of the timer
 */
static void _irq_enable(tim_t tim)
{
    assert(tim < TIMER_NUMOF);

    /* enable global timer interrupt for channel A */
    IRQn_Type irqn = GPTIMER_0A_IRQN + (2 * tim);
    NVIC_SetPriority(irqn, TIMER_IRQ_PRIO);
    NVIC_EnableIRQ(irqn);
    /* and channel B, if enabled */
    if(timer_config[tim].chn == 2) {
        irqn++;
        NVIC_SetPriority(irqn, TIMER_IRQ_PRIO);
        NVIC_EnableIRQ(irqn);
    }
}

/**
 * @brief   Get the GPT register base for a timer
 *
 * @param[in] tim   index of the timer
 *
 * @return          base address
 */
static inline gpt_reg_t *dev(tim_t tim)
{
    assert(tim < TIMER_NUMOF);

    return ((gpt_reg_t *)(GPT0_BASE | (((uint32_t)tim) << 12)));
}

uword_t timer_query_freqs_numof(tim_t dev)
{
    assert(dev < TIMER_NUMOF);
    /* 32 bit timers only work at CPU clock */
    if (timer_config[dev].cfg == GPT_CFG_32T) {
        return 1;
    }

    return 256;
}

uword_t timer_query_channel_numof(tim_t dev)
{
    assert(dev < TIMER_NUMOF);
    return timer_config[dev].chn;
}

uint32_t timer_query_freqs(tim_t dev, uword_t index)
{
    assert(dev < TIMER_NUMOF);

    /* 32 bit timers only work at CPU clock */
    if (timer_config[dev].cfg == GPT_CFG_32T) {
        if (index) {
            return 0;
        }
        return RCOSC48M_FREQ;
    }

    if (index > UINT8_MAX) {
        return 0;
    }
    return RCOSC48M_FREQ / (index + 1);
}

int timer_init(tim_t tim, uint32_t freq, timer_cb_t cb, void *arg)
{
    DEBUG("timer_init(%u, %" PRIu32 ")\n", tim, freq);
    /* make sure given timer is valid */
    if (tim >= TIMER_NUMOF) {
        return -1;
    }

    /* enable the timer clock */
    power_clock_enable_gpt(tim);

    /* disable (and reset) timer */
    dev(tim)->CTL = 0;

    /* save context */
    isr_ctx[tim].cb = cb;
    isr_ctx[tim].arg = arg;

    uint32_t chan_mode = (GPT_TXMR_TXMR_PERIODIC | GPT_TXMR_TXMIE);
    uint32_t prescaler = 0;
    if (timer_config[tim].cfg == GPT_CFG_32T) {
        if (timer_config[tim].chn > 1) {
            DEBUG("timer_init: in 32Bit mode single channel only!\n");
            return -1;
        }
        if (freq != RCOSC48M_FREQ) {
            DEBUG("timer_init: in 32Bit mode freq must equal system clock!\n");
            return -1;
        }
        chan_mode |= GPT_TXMR_TXCDIR_UP;
    }
    else if (timer_config[tim].cfg == GPT_CFG_16T) {
        /* prescaler only available in 16Bit mode */
        prescaler = RCOSC48M_FREQ;
        prescaler += freq / 2;
        prescaler /= freq;
        if (prescaler > 0) {
            prescaler--;
        }
        if (prescaler > 255) {
            prescaler = 255;
        }
        dev(tim)->TAILR = LOAD_VALUE;
        dev(tim)->TAPR = prescaler;
    }
    else {
        DEBUG("timer_init: invalid timer config must be 16 or 32Bit mode!\n");
        return -1;
    }
    /* configure channels and start timer */
    dev(tim)->CFG  = timer_config[tim].cfg;
    dev(tim)->CTL = GPT_CTL_TAEN;
    dev(tim)->TAMR = chan_mode;

    if (timer_config[tim].chn == 2) {
        /* set the timer speed */
        dev(tim)->TBPR = prescaler;
        dev(tim)->TBMR = chan_mode;
        dev(tim)->TBILR = LOAD_VALUE;
        dev(tim)->CTL = GPT_CTL_TAEN | GPT_CTL_TBEN;
    }
    /* enable timer IRQs */
    _irq_enable(tim);

    return 0;
}

int timer_set_absolute(tim_t tim, int channel, unsigned int value)
{
    DEBUG("timer_set_absolute(%u, %u, %u)\n", tim, channel, value);

    if ((tim >= TIMER_NUMOF) || (channel >= timer_config[tim].chn)) {
        return -1;
    }

    dev(tim)->ICLR = chn_isr_cfg[channel].flag;
    if (channel == 0) {
        dev(tim)->TAMATCHR = (timer_config[tim].cfg == GPT_CFG_32T) ?
                             value : (LOAD_VALUE - value);
    }
    else {
        dev(tim)->TBMATCHR = (timer_config[tim].cfg == GPT_CFG_32T) ?
                             value : (LOAD_VALUE - value);
    }

    /* unmask IRQ */
    dev(tim)->IMR |= chn_isr_cfg[channel].flag;

    return 0;
}

int timer_clear(tim_t tim, int channel)
{
    DEBUG("timer_clear(%u, %d)\n", tim, channel);
    if ((tim >= TIMER_NUMOF) || (channel >= timer_config[tim].chn)) {
        return -1;
    }
    /* clear interrupt flags */
    dev(tim)->IMR &= ~(chn_isr_cfg[channel].flag);

    return 0;
}

unsigned int timer_read(tim_t tim)
{
    DEBUG("timer_read(%u)\n", tim);
    if (tim >= TIMER_NUMOF) {
        return 0;
    }
    if (timer_config[tim].cfg == GPT_CFG_32T) {
        return dev(tim)->TAV;
    }
    return LOAD_VALUE - (dev(tim)->TAV & 0xFFFF);
}

void timer_stop(tim_t tim)
{
    DEBUG("timer_stop(%u)\n", tim);
    if (tim < TIMER_NUMOF) {
        dev(tim)->CTL = 0;
    }
}

void timer_start(tim_t tim)
{
    DEBUG("timer_start(%u)\n", tim);

    if (tim < TIMER_NUMOF) {
        if (timer_config[tim].chn == 1) {
            dev(tim)->CTL = GPT_CTL_TAEN;
        }
        else if (timer_config[tim].chn == 2) {
            dev(tim)->CTL = GPT_CTL_TAEN | GPT_CTL_TBEN;
        }
    }
}

/**
 * @brief   Timer interrupt handler
 *
 * @param[in] tim   index of the timer
 * @param[in] chn   channel number (0=A, 1=B)
 */
static void irq_handler(tim_t tim, int channel)
{
    assert(tim < TIMER_NUMOF);
    assert(channel < timer_config[tim].chn);

    uint32_t mis;
    /* Latch the active interrupt flags */
    mis = dev(tim)->MIS & chn_isr_cfg[channel].mask;
    /* Clear the latched interrupt flags */
    dev(tim)->ICLR = mis;

    if (mis & chn_isr_cfg[channel].flag) {
        /* Disable further match interrupts for this timer/channel */
        dev(tim)->IMR &= ~chn_isr_cfg[channel].flag;
        /* Invoke the callback function */
        isr_ctx[tim].cb(isr_ctx[tim].arg, channel);
    }

    cortexm_isr_end();
}

void isr_timer0_chan0(void) {irq_handler(0, 0);}
void isr_timer0_chan1(void) {irq_handler(0, 1);}
void isr_timer1_chan0(void) {irq_handler(1, 0);}
void isr_timer1_chan1(void) {irq_handler(1, 1);}
void isr_timer2_chan0(void) {irq_handler(2, 0);}
void isr_timer2_chan1(void) {irq_handler(2, 1);}
void isr_timer3_chan0(void) {irq_handler(3, 0);}
void isr_timer3_chan1(void) {irq_handler(3, 1);}
```

### `cpu/cc26xx_cc13xx/vectors.c`

The excerpt starts at line 1 in the supplied material. Blank lines within the code are preserved. Controlled insertions may shift line numbers relative to upstream. Cite the line numbers in this question.

```c
/*
 * SPDX-FileCopyrightText: 2016 Leon George
 * SPDX-FileCopyrightText: 2020 Locha Inc
 * SPDX-License-Identifier: LGPL-2.1-only
 */

/**
 * @ingroup     cpu_cc26xx_cc13xx
 * @{
 *
 * @file
 * @brief       Interrupt vector definitions
 *
                                                   
                                                  
                                                         
 */

#include <stdint.h>
#include "cpu.h"
#include "board.h"
#include "vectors_cortexm.h"

/* define a local dummy handler as it needs to be in the same compilation unit
 * as the alias definition */
void dummy_handler(void) {
    dummy_handler_default();
}

/* CC26xx_CC13xx specific interrupt vectors */
WEAK_DEFAULT void isr_edge(void);
WEAK_DEFAULT void isr_i2c(void);
WEAK_DEFAULT void isr_rfc_cpe1(void);
WEAK_DEFAULT void isr_pka(void);
WEAK_DEFAULT void isr_aon_rtc(void);
WEAK_DEFAULT void isr_uart0(void);
WEAK_DEFAULT void isr_aux0_aon(void);
WEAK_DEFAULT void isr_ssi0(void);
WEAK_DEFAULT void isr_ssi1(void);
WEAK_DEFAULT void isr_rfc_cpe0(void);
WEAK_DEFAULT void isr_rfc_hw(void);
WEAK_DEFAULT void isr_rfc_cmd_ack(void);
WEAK_DEFAULT void isr_i2s(void);
WEAK_DEFAULT void isr_aux1_aon(void);
WEAK_DEFAULT void isr_watchdog(void);
WEAK_DEFAULT void isr_timer0_chan0(void);
WEAK_DEFAULT void isr_timer0_chan1(void);
WEAK_DEFAULT void isr_timer1_chan0(void);
WEAK_DEFAULT void isr_timer1_chan1(void);
WEAK_DEFAULT void isr_timer2_chan0(void);
WEAK_DEFAULT void isr_timer2_chan1(void);
WEAK_DEFAULT void isr_timer3_chan0(void);
WEAK_DEFAULT void isr_timer3_chan1(void);
WEAK_DEFAULT void isr_crypto_res(void);
WEAK_DEFAULT void isr_dma(void);
WEAK_DEFAULT void isr_dmaerr(void);
WEAK_DEFAULT void isr_flash(void);
WEAK_DEFAULT void isr_se0(void);
WEAK_DEFAULT void isr_aux_ce(void);
WEAK_DEFAULT void isr_aon_prog(void);
WEAK_DEFAULT void isr_dyn_prog(void);
WEAK_DEFAULT void isr_comp(void);
WEAK_DEFAULT void isr_adc(void);
WEAK_DEFAULT void isr_trng(void);
#ifdef CPU_VARIANT_X2
WEAK_DEFAULT void isr_osc(void);
WEAK_DEFAULT void isr_aux_timer2(void);
WEAK_DEFAULT void isr_uart1(void);
WEAK_DEFAULT void isr_batmon(void);
#endif // CPU_VARIANT_X2

/* CPU specific interrupt vector table */
ISR_VECTOR(1) const isr_t vector_cpu[] = {
    isr_edge,              /* 16 AON edge detect                        */
    isr_i2c,               /* 17 I2C                                    */
    isr_rfc_cpe1,          /* 18 RF Command and Packet Engine 1         */
    isr_pka,               /* 19 PKA interrupt                          */
    isr_aon_rtc,           /* 20 AON RTC                                */
    isr_uart0,             /* 21 UART0 Rx and Tx                        */
    isr_aux0_aon,          /* 22 AUX event 0, through AON domain */
    isr_ssi0,              /* 23 SSI0 Rx and Tx                         */
    isr_ssi1,              /* 24 SSI1 Rx and Tx                         */
    isr_rfc_cpe0,          /* 25 RF Command and Packet Engine 0         */
    isr_rfc_hw,            /* 26 RF Core Hardware                       */
    isr_rfc_cmd_ack,       /* 27 RF Core Command Acknowledge            */
    isr_i2s,               /* 28 I2S                                    */
    isr_aux1_aon,          /* 29 AUX event 1, through AON domain */
    isr_watchdog,          /* 30 Watchdog timer                         */
    isr_timer0_chan0,      /* 31 Timer 0 subtimer A                     */
    isr_timer0_chan1,      /* 32 Timer 0 subtimer B                     */
    isr_timer1_chan0,      /* 33 Timer 1 subtimer A                     */
    isr_timer1_chan1,      /* 34 Timer 1 subtimer B                     */
    isr_timer2_chan0,      /* 35 Timer 2 subtimer A                     */
    isr_timer2_chan1,      /* 36 Timer 2 subtimer B                     */
    isr_timer3_chan0,      /* 37 Timer 3 subtimer A                     */
    isr_timer3_chan1,      /* 38 Timer 3 subtimer B                     */
    isr_crypto_res,        /* 39 Crypto Core Result available           */
    isr_dma,               /* 40 uDMA Software                          */
    isr_dmaerr,            /* 41 uDMA Error                             */
    isr_flash,             /* 42 Flash controller                       */
    isr_se0,               /* 43 Software Event 0                       */
    isr_aux_ce,            /* 44 AUX combined event, directly to MCU domain */
    isr_aon_prog,          /* 45 AON programmable 0                     */
    isr_dyn_prog,          /* 46 Dynamic Programmable interrupt (default source: PRCM) */
    isr_comp,              /* 47 AUX Comparator A                       */
    isr_adc,               /* 48 AUX ADC IRQ                            */
    isr_trng,              /* 49 TRNG event                             */
#ifdef CPU_VARIANT_X2
    isr_osc,               /* 50 Combined event from oscillator control */
    isr_aux_timer2,        /* 51 AUX Timer 2 event 0                    */
    isr_uart1,             /* 52 UART 1 RX and TX                       */
    isr_batmon,            /* 53 BATMON interrupt                       */
#endif // CPU_VARIANT_X2
};

#if IS_USED(CONFIG_CC26XX_CC13XX_UPDATE_CCFG)
/**
 * @brief   Set the bits of a CCFG bit field.
 *
 * Allows safe concatenation of values and protects with the mask
 * from setting unwanted bits.
 *
 * Example:
 *
 * ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ {.c}
 * uint32_t value = CCFG_SET_BITS(0xCA, 24, 0xFF000000)
                  & CCFG_SET_BITS(0xFE, 16, 0x00FF0000);
 * ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
 *
 * @param value        The bit value to set.
 * @param shift_amount The (to left) shift amount.
 * @param mask         The bit mask.
 */
#define CCFG_SET_BITS(value, shift_amount, mask) \
    (((uint32_t)(value)) << (shift_amount) | ~(mask))

extern cortexm_base_t cortex_vector_base;

__attribute__((section(".ccfg"), used))
ccfg_regs_t cc26xx_cc13xx_ccfg = {
    /* external LF clock configuration */
    .EXT_LF_CLK         = CCFG_SET_BITS(SET_EXT_LF_CLK_DIO,
                                        CCFG_EXT_LF_CLK_DIO_s,
                                        CCFG_EXT_LF_CLK_DIO_m)
                        & CCFG_SET_BITS(SET_EXT_LF_CLK_RTC_INCREMENT,
                                        CCFG_EXT_LF_CLK_RTC_INCREMENT_s,
                                        CCFG_EXT_LF_CLK_RTC_INCREMENT_m),
    /* misc */
    .MODE_CONF_1        =
#ifdef CPU_VARIANT_X2
                        /* only x2 CPUs allow TCXO settings */
                          CCFG_SET_BITS(SET_MODE_CONF_1_TCXO_TYPE,
                                        CCFG_MODE_CONF_1_TCXO_TYPE_s,
                                        CCFG_MODE_CONF_1_TCXO_TYPE_m)
                        & CCFG_SET_BITS(SET_MODE_CONF_1_TCXO_MAX_START,
                                        CCFG_MODE_CONF_1_TCXO_MAX_START_s,
                                        CCFG_MODE_CONF_1_TCXO_MAX_START_m)
                        & CCFG_SET_BITS(SET_MODE_CONF_1_ALT_DCDC_VMIN,
                                        CCFG_MODE_CONF_1_ALT_DCDC_VMIN_s,
                                        CCFG_MODE_CONF_1_ALT_DCDC_VMIN_m)
#else
                          CCFG_SET_BITS(SET_MODE_CONF_1_ALT_DCDC_VMIN,
                                        CCFG_MODE_CONF_1_ALT_DCDC_VMIN_s,
                                        CCFG_MODE_CONF_1_ALT_DCDC_VMIN_m)
#endif /* CPU_VARIANT_X2 */
                        & CCFG_SET_BITS(SET_MODE_CONF_1_ALT_DCDC_DITHER_EN,
                                        CCFG_MODE_CONF_1_ALT_DCDC_DITHER_EN_s,
                                        CCFG_MODE_CONF_1_ALT_DCDC_DITHER_EN_m)
                        & CCFG_SET_BITS(SET_MODE_CONF_1_ALT_DCDC_IPEAK,
                                        CCFG_MODE_CONF_1_ALT_DCDC_IPEAK_s,
                                        CCFG_MODE_CONF_1_ALT_DCDC_IPEAK_m)
                        & CCFG_SET_BITS(SET_MODE_CONF_1_DELTA_IBIAS_INIT,
                                        CCFG_MODE_CONF_1_DELTA_IBIAS_INIT_s,
                                        CCFG_MODE_CONF_1_DELTA_IBIAS_INIT_m)
                        & CCFG_SET_BITS(SET_MODE_CONF_1_DELTA_IBIAS_OFFSET,
                                        CCFG_MODE_CONF_1_DELTA_IBIAS_OFFSET_s,
                                        CCFG_MODE_CONF_1_DELTA_IBIAS_OFFSET_m)
                        & CCFG_SET_BITS(SET_MODE_CONF_1_XOSC_MAX_START,
                                        CCFG_MODE_CONF_1_XOSC_MAX_START_s,
                                        CCFG_MODE_CONF_1_XOSC_MAX_START_m),
    /* misc */
    .SIZE_AND_DIS_FLAGS = CCFG_SET_BITS(SET_SIZE_AND_DIS_FLAGS_SIZE_OF_CCFG,
                                        CCFG_SIZE_AND_DIS_FLAGS_SIZE_OF_CCFG_s,
                                        CCFG_SIZE_AND_DIS_FLAGS_SIZE_OF_CCFG_m)
                        & CCFG_SET_BITS(SET_SIZE_AND_DIS_FLAGS_DISABLE_FLAGS,
                                        CCFG_SIZE_AND_DIS_FLAGS_DISABLE_FLAGS_s,
                                        CCFG_SIZE_AND_DIS_FLAGS_DISABLE_FLAGS_m)
                        & CCFG_SET_BITS(SET_SIZE_AND_DIS_FLAGS_DIS_TCXO,
                                        CCFG_SIZE_AND_DIS_FLAGS_DIS_TCXO_s,
                                        CCFG_SIZE_AND_DIS_FLAGS_DIS_TCXO_m)
                        & CCFG_SET_BITS(SET_SIZE_AND_DIS_FLAGS_DIS_GPRAM,
                                        CCFG_SIZE_AND_DIS_FLAGS_DIS_GPRAM_s,
                                        CCFG_SIZE_AND_DIS_FLAGS_DIS_GPRAM_m)
                        & CCFG_SET_BITS(SET_SIZE_AND_DIS_FLAGS_DIS_ALT_DCDC_SETTING,
                                        CCFG_SIZE_AND_DIS_FLAGS_DIS_ALT_DCDC_SETTING_s,
                                        CCFG_SIZE_AND_DIS_FLAGS_DIS_ALT_DCDC_SETTING_m)
                        & CCFG_SET_BITS(SET_SIZE_AND_DIS_FLAGS_DIS_XOSC_OVR,
                                        CCFG_SIZE_AND_DIS_FLAGS_DIS_XOSC_OVR_s,
                                        CCFG_SIZE_AND_DIS_FLAGS_DIS_XOSC_OVR_m),
    /* misc */
    .MODE_CONF          = CCFG_SET_BITS(SET_MODE_CONF_VDDR_TRIM_SLEEP_DELTA,
                                        CCFG_MODE_CONF_VDDR_TRIM_SLEEP_DELTA_s,
                                        CCFG_MODE_CONF_VDDR_TRIM_SLEEP_DELTA_m)
                        & CCFG_SET_BITS(SET_MODE_CONF_DCDC_RECHARGE,
                                        CCFG_MODE_CONF_DCDC_RECHARGE_s,
                                        CCFG_MODE_CONF_DCDC_RECHARGE_m)
                        & CCFG_SET_BITS(SET_MODE_CONF_DCDC_ACTIVE,
                                        CCFG_MODE_CONF_DCDC_ACTIVE_s,
                                        CCFG_MODE_CONF_DCDC_ACTIVE_m)
                        & CCFG_SET_BITS(SET_MODE_CONF_VDDR_EXT_LOAD,
                                        CCFG_MODE_CONF_VDDR_EXT_LOAD_s,
                                        CCFG_MODE_CONF_VDDR_EXT_LOAD_m)
                        & CCFG_SET_BITS(SET_MODE_CONF_VDDS_BOD_LEVEL,
                                        CCFG_MODE_CONF_VDDS_BOD_LEVEL_s,
                                        CCFG_MODE_CONF_VDDS_BOD_LEVEL_m)
                        & CCFG_SET_BITS(SET_MODE_CONF_SCLK_LF_OPTION,
                                        CCFG_MODE_CONF_SCLK_LF_OPTION_s,
                                        CCFG_MODE_CONF_SCLK_LF_OPTION_m)
                        & CCFG_SET_BITS(SET_MODE_CONF_VDDR_TRIM_SLEEP_TC,
                                        CCFG_MODE_CONF_VDDR_TRIM_SLEEP_TC_s,
                                        CCFG_MODE_CONF_VDDR_TRIM_SLEEP_TC_m)
                        & CCFG_SET_BITS(SET_MODE_CONF_RTC_COMP,
                                        CCFG_MODE_CONF_RTC_COMP_s,
                                        CCFG_MODE_CONF_RTC_COMP_m)
                        & CCFG_SET_BITS(SET_MODE_CONF_XOSC_FREQ,
                                        CCFG_MODE_CONF_XOSC_FREQ_s,
                                        CCFG_MODE_CONF_XOSC_FREQ_m)
                        & CCFG_SET_BITS(SET_MODE_CONF_XOSC_CAP_MOD,
                                        CCFG_MODE_CONF_XOSC_CAP_MOD_s,
                                        CCFG_MODE_CONF_XOSC_CAP_MOD_m)
                        & CCFG_SET_BITS(SET_MODE_CONF_HF_COMP,
                                        CCFG_MODE_CONF_HF_COMP_s,
                                        CCFG_MODE_CONF_HF_COMP_m)
                        & CCFG_SET_BITS(SET_MODE_CONF_XOSC_CAPARRAY_DELTA,
                                        CCFG_MODE_CONF_XOSC_CAPARRAY_DELTA_s,
                                        CCFG_MODE_CONF_XOSC_CAPARRAY_DELTA_m)
                        & CCFG_SET_BITS(SET_MODE_CONF_VDDR_CAP,
                                        CCFG_MODE_CONF_VDDR_CAP_s,
                                        CCFG_MODE_CONF_VDDR_CAP_m),
    /* reserved for "future use" by Texas Instruments */
    .VOLT_LOAD_0        = 0xFFFFFFFF,
    .VOLT_LOAD_1        = 0xFFFFFFFF,
    .RTC_OFFSET         = 0xFFFFFFFF,
    .FREQ_OFFSET        = 0xFFFFFFFF,
    /* IEEE 802.15.4g MAC address */
    .IEEE_MAC_0         = 0xFFFFFFFF,
    .IEEE_MAC_1         = 0xFFFFFFFF,
    /* BLE MAC address */
    .IEEE_BLE_0         = 0xFFFFFFFF,
    .IEEE_BLE_1         = 0xFFFFFFFF,
    /* bootloader */
    .BL_CONFIG          = CCFG_SET_BITS(SET_BL_CONFIG_BOOTLOADER_ENABLE,
                                        CCFG_BL_CONFIG_BOOTLOADER_ENABLE_s,
                                        CCFG_BL_CONFIG_BOOTLOADER_ENABLE_m)
                        & CCFG_SET_BITS(SET_BL_CONFIG_BL_LEVEL,
                                        CCFG_BL_CONFIG_BL_LEVEL_s,
                                        CCFG_BL_CONFIG_BL_LEVEL_m)
                        & CCFG_SET_BITS(SET_BL_CONFIG_BL_PIN_NUMBER,
                                        CCFG_BL_CONFIG_BL_PIN_NUMBER_s,
                                        CCFG_BL_CONFIG_BL_PIN_NUMBER_m)
                        & CCFG_SET_BITS(SET_BL_CONFIG_BL_ENABLE,
                                        CCFG_BL_CONFIG_BL_ENABLE_s,
                                        CCFG_BL_CONFIG_BL_ENABLE_m),
    .ERASE_CONF         = 0xFFFFFFFF,
    /* debugging */
    .CCFG_TI_OPTIONS    = 0xFFFFFF00,
    .CCFG_TAP_DAP_0     = CCFG_SET_BITS(SET_CCFG_TAP_DAP_0_CPU_DAP_ENABLE,
                                        CCFG_CCFG_TAP_DAP_0_CPU_DAP_ENABLE_s,
                                        CCFG_CCFG_TAP_DAP_0_CPU_DAP_ENABLE_m)
                        & CCFG_SET_BITS(SET_CCFG_TAP_DAP_0_PWRPROF_TAP_ENABLE,
                                        CCFG_CCFG_TAP_DAP_0_PWRPROF_TAP_ENABLE_s,
                                        CCFG_CCFG_TAP_DAP_0_PWRPROF_TAP_ENABLE_m)
                        & CCFG_SET_BITS(SET_CCFG_TAP_DAP_0_TEST_TAP_ENABLE,
                                        CCFG_CCFG_TAP_DAP_0_TEST_TAP_ENABLE_s,
                                        CCFG_CCFG_TAP_DAP_0_TEST_TAP_ENABLE_m),
    /* PBIST2, PBIST1 and AON disabled by default */
    .CCFG_TAP_DAP_1     = 0xFF000000,
    /* flash image vector table */
    .IMAGE_VALID_CONF   = (reg32_t)&cortex_vector_base,
    /* flash sector write protections */
    .CCFG_PROT_31_0     = 0xFFFFFFFF,
    .CCFG_PROT_63_32    = 0xFFFFFFFF,
    .CCFG_PROT_95_64    = 0xFFFFFFFF,
    .CCFG_PROT_127_96   = 0xFFFFFFFF,
};
#endif /* IS_USED(CONFIG_CC26XX_CC13XX_UPDATE_CCFG) */

/** @} */
```

## Assumptions

- TIMER_NUMOF >= 1, timer 0 channel A exists and timer_init succeeds.
- Do not assume a timer reinitialization begins with its controller IRQ disabled or with no stale pending state.


<!-- interruptlens-metadata
format_version: 1
task:
  project: riot
  commit: 3043486c9b9c5a60a7abdf8d5e906b8f0bf5c776
  platform: ARM-Cortex-M/CC26xx-CC13xx
  task_context: Analyze RIOT timer 0 channel A, its initial callback installation
    and one-shot match dispatch.
  assumptions:
  - TIMER_NUMOF >= 1, timer 0 channel A exists and timer_init succeeds.
  - Do not assume a timer reinitialization begins with its controller IRQ disabled
    or with no stale pending state.
  source_scope: pinned-file-bundle; not a complete build closure
  question_id: comprehension-018
  question: On the successful timer_init path, are cb/arg installed before this call
    enables the NVIC IRQ, and what priority does it request? Does this prove exclusion
    during reinitialization?
materials:
- file: cpu/cc26xx_cc13xx/periph/timer.c
  source_path: sources/riot/cpu/cc26xx_cc13xx/periph/timer.c
  source_sha256: b69872a93a16027599697c480948e57d665cfd2000e5d56ed1c183598ce3dbeb
  start_line: 1
  end_line: 305
  prefix_blank_lines: 0
  suffix_blank_lines: 0
  code_added_newline: false
  sha256: b69872a93a16027599697c480948e57d665cfd2000e5d56ed1c183598ce3dbeb
- file: cpu/cc26xx_cc13xx/vectors.c
  source_path: sources/riot/cpu/cc26xx_cc13xx/vectors.c
  source_sha256: 88eedb87d3f171faf889c03bb3603bd7a77dcd45fbd587ec5d22312c4f260ca4
  start_line: 1
  end_line: 288
  prefix_blank_lines: 0
  suffix_blank_lines: 0
  code_added_newline: false
  sha256: 88eedb87d3f171faf889c03bb3603bd7a77dcd45fbd587ec5d22312c4f260ca4
-->
