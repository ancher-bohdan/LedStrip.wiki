The family of STM32 microcontrollers have a remarkable ability to freeze its timer, when the FW halt on breakpoints, during the debug session.

It might be useful during debugging some bugs, related to DMA transferring or timer working bugs.

To do it add following line of code into initialization routine. (Here we use function from HAL library - most popular family on STM32 controllers)

`  HAL_DBGMCU_EnableDBGStandbyMode();`

  `HAL_DBGMCU_EnableDBGStopMode();`
  
  `__HAL_DBGMCU_FREEZE_TIM2();`

BE AWARE. Following code definitely will be working on STM32F407 discovery board. For some board (STM32F0 in particular) to make things work you need to allow clocking of DEBUG module in RCC. For additional information see reference manual for your controller.