---
title: Microcontroller Code
---

## Overview

This C program runs on a PIC18F57Q43 Curiosity Nano and was built with MPLAB X and the XC8 compiler. It monitors the current drawn from the board's 5 V motor output by reading a 0.1 Ω sense resistor, amplified by an op amp, with the microcontroller's analog-to-digital converter. Sixteen readings are averaged to reduce noise and converted to milliamps. A yellow LED shows that a load is drawing current (100 mA or more), and a red LED warns of high current (2.5 A or more). The measured value is also sent over UART at 115200 baud twice a second through the ribbon cable connector. The firmware only monitors and reports; the power outputs are controlled by the hardware and stay on whenever 12 V is applied.

## Code

```c
/*
 * Power board monitor - PIC18F57Q43 Curiosity Nano, MPLAB XC8
 *
 * Power on J4, J5 and J6 is hardwired: it is on whenever 12 V is on J1.
 * This program only watches the motor 5 V current (J5) and reports it.
 * It CANNOT switch any output off.
 *
 *   RA0  current sense (0.1 ohm x gain of 11 = 1.1 V per amp)
 *   RD0  D1 red LED     - motor current too high
 *   RD1  D2 yellow LED  - something is drawing current from J5
 *   RC6  UART TX (J9 pin 1), 115200 8N1
 */
#pragma config FEXTOSC = OFF
#pragma config RSTOSC = HFINTOSC_64MHZ
#pragma config WDTE = OFF

#include <xc.h>
#include <stdint.h>
#include <stdio.h>

#define _XTAL_FREQ 64000000UL

#define LOAD_ON_MA   100   /* yellow LED threshold */
#define OVER_MA     2500   /* red LED threshold    */
#define CLEAR_MA    2300   /* red LED turns off below this */

static void init(void)
{
    /* LEDs */
    ANSELDbits.ANSELD0 = 0;
    ANSELDbits.ANSELD1 = 0;
    LATDbits.LATD0 = 0;
    LATDbits.LATD1 = 0;
    TRISDbits.TRISD0 = 0;
    TRISDbits.TRISD1 = 0;

    /* ADC on RA0, reference = VDD (5 V) */
    TRISAbits.TRISA0 = 1;
    ANSELAbits.ANSELA0 = 1;
    ADPCH = 0x00;
    ADREF = 0x00;
    ADCLK = 31;                 /* 64 MHz / 64 = 1 MHz */
    ADACQH = 0;
    ADACQL = 64;
    ADCON0bits.FM = 1;          /* right justified */
    ADCON0bits.ON = 1;

    /* UART1 TX on RC6 */
    ANSELCbits.ANSELC6 = 0;
    LATCbits.LATC6 = 1;
    TRISCbits.TRISC6 = 0;
    RC6PPS = 0x20;              /* U1TX */
    U1BRGH = 0;
    U1BRGL = 138;               /* 115200 baud */
    U1CON0 = 0xA0;              /* high speed, TX enable, 8N1 */
    U1CON1bits.ON = 1;
}

/* lets printf() send over the UART */
void putch(char c)
{
    while (!PIR4bits.U1TXIF) { }
    U1TXB = c;
}

/* average of 16 readings, converted to milliamps */
static uint16_t read_motor_mA(void)
{
    uint32_t sum = 0;

    for (uint8_t i = 0; i < 16; i++) {
        ADCON0bits.GO = 1;
        while (ADCON0bits.GO) { }
        sum += ADRES;
        __delay_ms(1);
    }
    /* mA = counts * 5000 mV / 4096 / 1.1 */
    return (uint16_t)((sum / 16) * 50000UL / 45056UL);
}

void main(void)
{
    uint8_t over = 0;

    init();

    while (1) {
        uint16_t mA = read_motor_mA();

        if (mA >= OVER_MA)       over = 1;
        else if (mA < CLEAR_MA)  over = 0;

        LATDbits.LATD0 = over;
        LATDbits.LATD1 = (mA >= LOAD_ON_MA);

        printf("J5 current: %u mA%s\r\n", mA, over ? "  OVERCURRENT" : "");
        __delay_ms(500);
    }
}
```

![3D view of the PCB](PCB_3D.png){ width="100%" }

**Figure:** This is a 3D view of my PCB.
