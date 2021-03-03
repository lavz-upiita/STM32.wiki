For this tutorial a Nucleo-32 board was used ([nucleo-f303k8](https://www.st.com/en/evaluation-tools/nucleo-f303k8.html)).
# Configuring board on STM32CubeIDE
Start STM32CubeIDE, you will be asked to select a _workspace_ (a directory where you keep all your project files). Start a new project (**File > New > STM32Project**)

![](https://github.com/lavz-upiita/WikiImages/blob/master/WikiImages/STM32CubeIDE_T1/STM32CubeIDE_T1_1.png)
![](https://github.com/lavz-upiita/WikiImages/blob/master/WikiImages/STM32CubeIDE_T1/STM32CubeIDE_T1_2.png)

A _Target Selection_ window will be presented, select your board (or your microcontroller) and give your project a name.

![](https://github.com/lavz-upiita/WikiImages/blob/master/WikiImages/STM32CubeIDE_T1/STM32CubeIDE_T1_3.png)
![](https://github.com/lavz-upiita/WikiImages/blob/master/WikiImages/STM32CubeIDE_T1/STM32CubeIDE_T1_4.png)

You will be asked to initialize all peripherals with their default mode, click 'Yes'. Also, if you don't have microcontroller firmware downloaded, STM32CubeIDE will start to download it.

![](https://github.com/lavz-upiita/WikiImages/blob/master/WikiImages/STM32CubeIDE_T1/STM32CubeIDE_T1_5.png)
![](https://github.com/lavz-upiita/WikiImages/blob/master/WikiImages/STM32CubeIDE_T1/STM32CubeIDE_T1_6.png)

## Configuring clock
Now, as first step, is a good idea to configure the clock system in the _Clock Configuration_ tab. In the image below, you can see highlighted in red the _PLL Source Mux_ where _HSE_ stands for high-speed external clock source and _HSI_ for internal clock source; highlighted in green you can see system clock frequency and highlighted in blue you can see different clocks and their frequencies for peripherals and timers.
Note: you should have a look to your mcu [datasheet](https://www.st.com/resource/en/datasheet/stm32f303k8.pdf) in order to know [which clock source is connected to which peripheral](https://github.com/lavz-upiita/WikiImages/blob/master/WikiImages/STM32CubeIDE_T1/stm32f303k8_page13.pdf). However, for this example both timer clocks have the same frequency.

![](https://github.com/lavz-upiita/WikiImages/blob/master/WikiImages/STM32CubeIDE_T1/STM32CubeIDE_T1_7.png)

## Configuring peripherals
Now, at the _Pinout & Configuration_ tab, you need to configure peripherals. For this example, three timers are needed, first one to create a time base, second one to read a quadrature encoder and third one to generate PWM signal. Timer frequency is given by the following formula:

Tf = APBx_CLK/((PSC+1)(ARR+1))
where APBx_CLK stands for APB Bus frequency, PSC stands for prescaler and ARR stands for AutoReload Register. PSC and ARR could be 16-bit or 32-bit values, it depends on timer chosen.

### Time base timer
For this mcu, and many others from STM32 family, TIM6 and TIM7 are 16-bit basic timers; they are ideal to create a time base. A 1kHz time base is needed to compute every 1ms the position control (sample time); so PSC and ARR were set up as follows: Tf = 64e6/((639+1)(99+1)) = 1KHz.

So, you need to activate TIM6 and set it up.

![](https://github.com/lavz-upiita/WikiImages/blob/master/WikiImages/STM32CubeIDE_T1/STM32CubeIDE_T1_8.png)

As is needed to create an interruption every 1ms, you need to tell STM32CubeMX to activate TIM6 interruptions. So you need to edit the NVIC settings and give TIM6 priority '1' (the lower value the higher priority).

![](https://github.com/lavz-upiita/WikiImages/blob/master/WikiImages/STM32CubeIDE_T1/STM32CubeIDE_T1_9.png)

### Timer encoder mode
Now it's time to configure timer to read encoder; for this you can choose a timer with at least two channels, or if your encoder's resolution is too high maybe a 32-bit timer is a good idea. For this example, a 360 CPR (counts per revolution)[ encoder and a dc gear motor](https://www.phidgets.com/?tier=3&catid=20&pcid=17&prodid=281) (50+801/895:1 gear ratio) were used; so TIM3 ARR value is 36644 because 2\*360\*(50+801/895)=36644.3798, that means a resolution of 9.824e-3 degrees for output shaft.

![](https://github.com/lavz-upiita/WikiImages/blob/master/WikiImages/STM32CubeIDE_T1/STM32CubeIDE_T1_10.png)

### PWM generation
As it was said before, all timers frequency is given by the formula Tf = APBx_CLK/((PSC+1)(ARR+1)); but in PWM Generation ARR register maximum value will define PWM's resolution; for example if ARR equals 999, you can make changes of 0.1% of duty cycle. For this tutorial, a 60Hz and 0.1% duty cycle resolution were chosen, so Tf=64e6/((1065+1)(999+1))=60.037Hz

![](https://github.com/lavz-upiita/WikiImages/blob/master/WikiImages/STM32CubeIDE_T1/STM32CubeIDE_T1_11.png)
![](https://github.com/lavz-upiita/WikiImages/blob/master/WikiImages/STM32CubeIDE_T1/STM32CubeIDE_T1_12.png)

### GPIOs
Two GPIO pins are needed to change rotation direction of DC motor, you can simply click a pin and set it up as an input or output. Also, you can name it with a label.

![](https://github.com/lavz-upiita/WikiImages/blob/master/WikiImages/STM32CubeIDE_T1/STM32CubeIDE_T1_13.png)
![](https://github.com/lavz-upiita/WikiImages/blob/master/WikiImages/STM32CubeIDE_T1/STM32CubeIDE_T1_14.png)
![](https://github.com/lavz-upiita/WikiImages/blob/master/WikiImages/STM32CubeIDE_T1/STM32CubeIDE_T1_15.png)

### Serial communication
As a nucleo board was used for this tutorial, USART2 was set up by default, however Baud Rate was changed to 115200 bits/s.

![](https://github.com/lavz-upiita/WikiImages/blob/master/WikiImages/STM32CubeIDE_T1/STM32CubeIDE_T1_16.png)

# Code generation
Once you have finished setting up your board, you can generate code with _Device Configuration Tool Code Generation_ icon.

![](https://github.com/lavz-upiita/WikiImages/blob/master/WikiImages/STM32CubeIDE_T1/STM32CubeIDE_T1_17.png)

Now, you can see _Core_ folder, _Inc_ and _Src_ subfolders. _Inc_ has header files (*.h) and _Src_ has code files (*.c).

![](https://github.com/lavz-upiita/WikiImages/blob/master/WikiImages/STM32CubeIDE_T1/STM32CubeIDE_T1_18.png)

First, you need to add some libraries in _main.h_.
**Note**: there are some user code sections, if you put some code outside these sections, it will be deleted when you re-generate code.

```
/* Private includes ----------------------------------------------------------*/
/* USER CODE BEGIN Includes */
#include "stdio.h"
#include "stdlib.h"
#include "math.h"
/* USER CODE END Includes */
```