# mikroSDK API

_Application programming interfaces (APIs) abstract device-specific components, allowing access to MCU features without needing to interact with lower-level software or hardware. APIs simplify and accelerate application software development and code reuse across mikroSDK platform._

## Driver Layer
The Drivers API allows access to interface with general purpose microcontroller functionality. This layer saves developers time since they no longer need to reinvent commonly used services and do not typically need to interface directly with the hardware. This enables shorter development cycles, rapid prototyping and code re-use on different hardware platforms.

**Following drivers are available:**

| Driver      | Description                                                                  |
|-------------|------------------------------------------------------------------------------|
| [Digital Out](https://docs.mikroe.com/mikrosdk/ref-manual/group__digoutgroup.html) | Digital out driver interface to configure and control a digital output pin.  |
| [Digital In](https://docs.mikroe.com/mikrosdk/ref-manual/group__digingroup.html)  | Digital in driver interface to configure and read a digital input pin.       |
| [Port](https://docs.mikroe.com/mikrosdk/ref-manual/group__portgroup.html)        | Port driver interface to configure and read/write a digital port.            |
| [Analog In](https://docs.mikroe.com/mikrosdk/ref-manual/group__drvadcgroup.html)   | Analog in driver interface to configure and read analog value.               |
| [I2C Master](https://docs.mikroe.com/mikrosdk/ref-manual/group__drvi2cgroup.html)  | I2C Master driver interface to configure and communicate via I2C serial bus. |
| [SPI Master](https://docs.mikroe.com/mikrosdk/ref-manual/group__drvspigroup.html)  | SPI Master driver interface to configure and communicate via SPI serial bus. |
| [UART](https://docs.mikroe.com/mikrosdk/ref-manual/group__drvuartgroup.html)        | UART driver interface to configure and communication with UART devices.      |
| [PWM](https://docs.mikroe.com/mikrosdk/ref-manual/group__drvpwmgroup.html)         | PWM driver interface to configure and control pulse-width modulation.        |

## Hardware Abstraction Layer
Hardware Abstraction Layer ( HAL ) is a layer of code that allows driver interaction with a hardware device at a general or abstract level rather than at a detailed hardware level. HAL can be called from either the DRV layer or directly from user code. In either case, the calling program can interact with the device in a more general way than it would otherwise.

| HAL Driver      																			  | Description                                                 |
|---------------------------------------------------------------------------------------------|-------------------------------------------------------------|
| [GPIO HAL](https://docs.mikroe.com/mikrosdk/ref-manual/group__halgpiogroup.html)            | API for configuring and manipulating GPIO HAL module.       |
| [ADC HAL](https://docs.mikroe.com/mikrosdk/ref-manual/group__haladcgroup.html)              | API for configuring and manipulating ADC HAL module.        |
| [I2C Master HAL](https://docs.mikroe.com/mikrosdk/ref-manual/group__hali2cgroup.html)       | API for configuring and manipulating I2C Master HAL module. |
| [SPI Master HAL](https://docs.mikroe.com/mikrosdk/ref-manual/group__halspimastergroup.html) | API for configuring and manipulating SPI Master HAL module. |
| [UART HAL](https://docs.mikroe.com/mikrosdk/ref-manual/group__haluartgroup.html)            | API for configuring and manipulating UART HAL module. 		|
| [PWM HAL](https://docs.mikroe.com/mikrosdk/ref-manual/group__halpwmgroup.html)              | API for configuring and manipulating PWM HAL module.        |

## Application Framework
Collection of individual frameworks providing rich functionalities for application development.

| Library         | Description                                                                       |
|-----------------|-----------------------------------------------------------------------------------|
| [Graphic Library](https://docs.mikroe.com/mikrosdk/ref-manual/group__glgroup.html) | Graphic library interface for drawing graphical primitives to display.            |
| [Touch Panel](https://docs.mikroe.com/mikrosdk/ref-manual/group__tpgroup.html)     | Touch panel library interface to configure and get input from touch panel device. |
| [Visual TFT](https://docs.mikroe.com/mikrosdk/ref-manual/group__vtftgroup.html)      | Visual TFT library interface to create Graphical User Interfaces.                 |
| [Logger](https://docs.mikroe.com/mikrosdk/ref-manual/group__loggroup.html)          | Logger library interface to write log messages to output device.                  |
| [SSD1963](https://docs.mikroe.com/mikrosdk/ref-manual/group__ssd1963.html) | API for configuring and manipulating SSD1963 Display Controller driver. |
| [FT5xx6 Touch Controller](https://docs.mikroe.com/mikrosdk/ref-manual/group__ft5xx6.html) | API for configuring and manipulating FT5xx6 Touch Controller driver. |

## mikroBUS
mikroBUS module provides macro definitions for mapping pins form mikroBUS slots to target MCU on board.

| Library | Description                                   |
|---------|-----------------------------------------------|
| [mikroBUS](https://github.com/MikroElektronika/mikrosdk_v2/blob/master/platform/mikrobus/lib/include/mikrobus.h) | The library for mikroBUS pins utility macros. |