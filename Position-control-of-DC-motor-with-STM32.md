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

where APBx_CLK stands for APB Bus frequency, PSC stands for prescaler and ARR stands for AutoReload Register. PSC and ARR could be 16-bit or 32-bit values, it depends on chosen timer.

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

You need to add some libraries in _main.h_. You should see that IDE _perspective_ has changed,  a perspective (in Eclipse based IDEs) is a set of windows, panes, and visuals that take up the IDE in support of a particular feature or programming mode. 

![](https://github.com/lavz-upiita/WikiImages/blob/master/WikiImages/STM32CubeIDE_T1/STM32CubeIDE_T1_19.png)


**Note**: there are some different user code sections, if you put some code outside these sections, it will be deleted when you re-generate code.

```
/* Private includes ----------------------------------------------------------*/
/* USER CODE BEGIN Includes */
#include "stdio.h"
#include "stdlib.h"
#include "math.h"
/* USER CODE END Includes */
```
Also, you need to start timers so add these code lines in _main.c_

```
/* USER CODE BEGIN 2 */
HAL_TIM_Base_Start_IT(&htim6);
HAL_TIM_Encoder_Start(&htim3, TIM_CHANNEL_1 | TIM_CHANNEL_2);
HAL_TIM_PWM_Start(&htim1, TIM_CHANNEL_1);
/* USER CODE END 2 */
```
Now, you must add code lines to file _stm32f3xx_it.c_. Here, you will put the code that will run every 1ms (because of interruption set up before).

You need to declare some variables, like a buffer were data sent through serial communication will be stored, a variable to read encoder and another ones that will be useful to control law.
```
/* Private variables ---------------------------------------------------------*/
/* USER CODE BEGIN PV */
char serial_msg[20];
uint8_t len_smsg;
uint16_t encoder_cnt;
const float dt = 1e-3;
const float kp = 2.55, ki = 0.1, kd = 0.01;
float t = 0.0, e = 0.0, e_ = 0.0, ie = 0.0, de = 0.0, path = 0.0, u = 0.0,
		pos = 0.0, def = 0.0, def_ = 0.0;
/* USER CODE END PV */
```
Also, you will need a function to change PWM Duty Cycle.
```
/* Private function prototypes -----------------------------------------------*/
/* USER CODE BEGIN PFP */
void PWM_ChangeDC(TIM_HandleTypeDef htim, float DC)
{
	if (DC > 1.0) DC = 1.0;
	unsigned int value = 0;
	value = (unsigned int)((htim.Init.Period+1)*DC-1);
	htim.Instance->CCR1 = value;
}
/* USER CODE END PFP */
```
You will need to call some extern handlers.
```
/* USER CODE BEGIN EV */
extern TIM_HandleTypeDef htim1;
extern TIM_HandleTypeDef htim3;
extern UART_HandleTypeDef huart2;
/* USER CODE END EV */
```
And finally, the code that computes control every 1ms.
```
  /* USER CODE BEGIN TIM6_DAC1_IRQn 0 */
	encoder_cnt = htim3.Instance->CNT;
	pos = encoder_cnt*360.0/((float)htim3.Init.Period);	//htim3.Init.Period=36644

	path = 60.0+45.0*sin(2*M_PI*t);

	e = path - pos;
	de = (e - e_)/dt;
	def = 0.833*def_ + 0.166*de;
	ie = ie + e*dt;
	u = kp*e + ki*ie + kd*def;
	u = abs(u)/12.0;

	if (e > 0)
	{
		HAL_GPIO_WritePin(GPIOB, MA_Pin, 1);
		HAL_GPIO_WritePin(MB_GPIO_Port, MB_Pin, 0);
	}
	else if (e < 0)
	{
		HAL_GPIO_WritePin(GPIOB, MA_Pin, 0);
		HAL_GPIO_WritePin(MB_GPIO_Port, MB_Pin, 1);
	}
	else
	{
		HAL_GPIO_WritePin(GPIOB, MA_Pin, 1);
		HAL_GPIO_WritePin(MB_GPIO_Port, MB_Pin, 1);
	}

	PWM_ChangeDC(htim1, u);

	def_ = def;
	e_ = e;
	t += dt;

	len_smsg = sprintf(serial_msg, "%3.4f\t%3.4f\n\r", path, pos);
	HAL_UART_Transmit(&huart2, (uint8_t *)serial_msg, len_smsg, 1);
  /* USER CODE END TIM6_DAC1_IRQn 0 */
```

Last but not least, you need to configure _sprintf_ function to allow work with float data type; this way will be easier send variables of interest like actual position, desired position or error signal, etc.

![](https://github.com/lavz-upiita/WikiImages/blob/master/WikiImages/STM32CubeIDE_T1/STM32CubeIDE_T1_20.png)
![](https://github.com/lavz-upiita/WikiImages/blob/master/WikiImages/STM32CubeIDE_T1/STM32CubeIDE_T1_21.png)

You can download all project from [here](https://github.com/lavz-upiita/STM32/blob/master/PositionControl/Tutorial.zip).

# Wiring

For this tutorial, an h-bridge from [pololu](https://www.pololu.com/product/1451) (VNH5019) was used to power DC motor; in the following image you can see the wiring diagram.

![](https://github.com/lavz-upiita/WikiImages/blob/master/WikiImages/STM32CubeIDE_T1/VNH5019_wiring.png)

# Running code

Now you need to build your project, you can click on _Build_ icon or click Project > Build Project, you should see a console message.

![](https://github.com/lavz-upiita/WikiImages/blob/master/WikiImages/STM32CubeIDE_T1/STM32CubeIDE_T1_22.png)

If there are no errors, you can upload your code to board (click on _Run_).

![](https://github.com/lavz-upiita/WikiImages/blob/master/WikiImages/STM32CubeIDE_T1/STM32CubeIDE_T1_23.png)

Finally, you can open a serial terminal to watch data, use Arduino serial plotter or make a python script to receive and store data.

![](https://github.com/lavz-upiita/WikiImages/blob/master/WikiImages/STM32CubeIDE_T1/STM32CubeIDE_T1_24.png)