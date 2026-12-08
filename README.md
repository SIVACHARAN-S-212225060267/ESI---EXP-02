# ESI---EXP-02

# EXP 02 – INTERFACING AND CONTROL OF A STEPPER MOTOR USING THE ARM LPC1768 PROCESSOR

**Name:** SIVACHARAN S
**Register Number:** 212225060267

## AIM
To write an embedded C program to interface a stepper motor with the ARM LPC1768 processor.

## COMPONENTS REQUIRED
### Hardware
- ARM LPC1768 development board
- Stepper motor

### Software
- Keil µVision 4.0 IDE

## PROCEDURE
1. Open Keil µVision and choose **Project → New µVision Project**.
2. Browse to the project folder, give the project a name and click **Save**.
3. In the **Select Device for Target** window, choose **NXP → LPC1768** and click **OK**.
4. Click **Yes** when asked to add the LPC17xx startup file.
5. Create a new file using **File → New** and type the program.
6. Save the file as `main.c`.
7. Right-click the target and add the required source and header files to the project.
8. Add `main.c` along with `system_LPC17xx.c`.
9. Build the project and correct any errors or warnings.
10. Open **Options for Target** to enable generation of the `.bin` file.
11. Set the IROM1 start address to `0x2000` (the bootloader occupies `0x0000–0x2000`).
12. Add the user command: `fromelf --bin projectname.axf --output filename.bin`
13. Under **C/C++ → Include Paths**, add the library folder (`00-libfiles`).
14. Rebuild the project and confirm the `.bin` file is created in the project folder.

## FILES ADDED
**Target 1**
- **Source Group 1:** `startup_LPC17xx.s`, `main.c`, `delay.c`, `system_LPC17xx.c`, `gpio.c`
- **Header:** `delay.h`, `stdutils.h`, `gpio.h`

## PIN DIAGRAM
<img width="391" height="276" alt="Pin diagram" src="https://github.com/user-attachments/assets/5dd93d95-c44c-4753-8b27-c4b61712e40b" />

## CIRCUIT DIAGRAM
<img width="434" height="327" alt="Circuit diagram" src="https://github.com/user-attachments/assets/dd20b717-628c-44b9-aef2-a04232214ffb" />

## PROGRAM
```c
#include <lpc17xx.h>
#include "gpio.h"

#define pin1 20
#define pin2 21
#define pin3 22
#define pin4 23
#define control LPC_GPIO1->FIOPIN

void cmotor1()
{
    control |=  (1 << pin1);
    control |=  (1 << pin2);
    control &= ~(1 << pin3);
    control &= ~(1 << pin4);
}

void cmotor2()
{
    control &= ~(1 << pin1);
    control |=  (1 << pin2);
    control |=  (1 << pin3);
    control &= ~(1 << pin4);
}

void cmotor3()
{
    control &= ~(1 << pin1);
    control &= ~(1 << pin2);
    control |=  (1 << pin3);
    control |=  (1 << pin4);
}

void cmotor4()
{
    control |=  (1 << pin1);
    control &= ~(1 << pin2);
    control &= ~(1 << pin3);
    control |=  (1 << pin4);
}

void delay_ms(unsigned int ms)
{
    unsigned int i, j;
    for (i = 0; i < ms; i++)
        for (j = 0; j < 20000; j++);
}

int main()
{
    SystemInit();                 // Clock and PLL configuration
    LPC_PINCON->PINSEL3 = 0x000000;
    LPC_GPIO1->FIODIR = (1 << pin1) | (1 << pin2) | (1 << pin3) | (1 << pin4);

    while (1)
    {
        cmotor1(); delay_ms(50);
        cmotor2(); delay_ms(50);
        cmotor3(); delay_ms(50);
        cmotor4(); delay_ms(50);
    }
}
```

## OUTPUT
<img width="543" height="606" alt="Output" src="https://github.com/user-attachments/assets/4246cd4b-25fe-4c6e-a9f6-157fb6e153cf" />

## RESULT
Thus, the stepper motor was interfaced with the ARM LPC1768 processor and its rotation was verified.
