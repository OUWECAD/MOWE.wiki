# Table of Contents
### Peripheral Drivers
**[aos_pd_adc.c](#aos_pd_adcc)**  
**[aos_pd_dma.c](#aos_pd_dmac)**  
**[aos_pd_gpio.c](#aos_pd_gpioc)**  
**[aos_pd_usart.c](#aos_pd_usartc)**  
**[aos_pd_tim.c](#aos_pd_timc)**  
**[aos_pd_stm32f0xx_it.c](#aos_pd_stm32f0xx_itc)**  
### Module Drivers
**[aos_md_dbase.c](#aos_md_dbasec)**  
**[aos_md_fe.c](#aos_md_fec)**  
### Inter-array Communication
**[aos_iac_routing.c](#aos_iac_routingc)**  
### Command Line Parser
**[aos_clp.c](#aos_clpc)**  

***

# Peripheral Drivers
## aos_pd_adc.c
| Routine | Input | Output | Description | Scope | Status | 
| ------- | ----- | ------ | ----------- | ----- | ------ |
| **MX_ADC_Init** | `void` | `void` | ADC init | global | Ready |
| **HAL_ADC_MspInit** | `ADC_HandleTypeDef* hadc` | `void` | ADC GPIO & clock init | global | Ready |
| **HAL_ADC_MspDeInit** | `ADC_HandleTypeDef* hadc` | `void` | ADC GPIO & clock deinit | global | Ready |

## aos_pd_dma.c
| Routine | Input | Output | Description | Scope | Status | 
| ------- | ----- | ------ | ----------- | ----- | ------ |
| **MX_DMA_Init** | `void` | `void` |  DMA init and enable DMA clock | global | Ready |
| **MX_DMA_PORT_FE_Init** | `void` | `void` | Port - Front-end DMA init | local | Ready |
| **MX_DMA_PORT_FE_Setup** | `UART_HandleTypeDef* huart` | `void` | Port - Front-end DMA setup | global | Ready |
| **MX_DMA_PORT_MEM1_Init** | `void` | `void` | Port - Memory 1 DMA init | global | Ready |
| **MX_DMA_PORT_MEM1_Setup** | `UART_HandleTypeDef* huart`,`uint8_t num`,`uint8_t start` | `void` | Port - Memory 1 DMA setup | global | Ready |
| **MX_DMA_PORT_MEM2_Init** | `void` | `void` | Port - Memory 2 DMA init | global | Ready |
| **MX_DMA_PORT_MEM2_Setup** | `UART_HandleTypeDef* huart`,`uint8_t num`,`uint8_t start` | `void` | Port - Memory 2 DMA setup | global | Ready |
| **MX_DMA_PORT_MEM3_Init** | `void` | `void` | Port - Memory 3 DMA init | global | Ready |
| **MX_DMA_PORT_MEM3_Setup** | `UART_HandleTypeDef* huart`,`uint8_t num`,`uint8_t start` | `void` | Port - Memory 3 DMA setup | global | Ready |
| **MX_DMA_PORT_MEM4_Init** | `void` | `void` | Port - Memory 4 DMA init | global | Ready |
| **MX_DMA_PORT_MEM4_Setup** | `UART_HandleTypeDef* huart`,`uint8_t num`,`uint8_t start` | `void` | Port - Memory 4 DMA setup | global | Ready |
| **MX_DMA_PORT_MEM5_Init** | `void` | `void` | Port - Memory 5 DMA init | global | Ready |
| **MX_DMA_PORT_MEM5_Setup** | `UART_HandleTypeDef* huart`,`uint8_t num`,`uint8_t start` | `void` | Port - Memory 5 DMA setup | global | Ready |
| **MX_DMA_PORT_MEM6_Init** | `void` | `void` | Port - Memory 6 DMA init | global | Ready |
| **MX_DMA_PORT_MEM6_Setup** | `UART_HandleTypeDef* huart`,`uint8_t num`,`uint8_t start` | `void` | Port - Memory 6 DMA setup | global | Ready |
| **MX_DMA_MEM_FE_Init** | `void` | `void` | Memory - Front-end DMA init | local | Not implemented |
| **MX_DMA_PORT_PORT_LINK1_Init** | `void` | `void` | Port - Port DMA init - Link 1 | global | Ready |
| **MX_DMA_PORT_PORT_LINK1_Setup** | `UART_HandleTypeDef* huartSrc`,`UART_HandleTypeDef* huartDst` | `void` | Port - Port DMA setup - Link 1 | global | Ready |
| **MX_DMA_PORT_PORT_LINK2_Init** | `void` | `void` | Port - Port DMA init - Link 2 | global | Ready |
| **MX_DMA_PORT_PORT_LINK2_Setup** | `UART_HandleTypeDef* huartSrc`,`UART_HandleTypeDef* huartDst` | `void` | Port - Port DMA setup - Link 2 | global | Ready |
| **MX_DMA_PORT_PORT_LINK3_Init** | `void` | `void` | Port - Port DMA init - Link 3 | global | Ready |
| **MX_DMA_PORT_PORT_LINK3_Setup** | `UART_HandleTypeDef* huartSrc`,`UART_HandleTypeDef* huartDst` | `void` | Port - Port DMA setup - Link 3 | global | Ready |
| **MX_DMA_PORT_PORT_LINK4_Init** | `void` | `void` | Port - Port DMA init - Link 4 | global | Ready |
| **MX_DMA_PORT_PORT_LINK4_Setup** | `UART_HandleTypeDef* huartSrc`,`UART_HandleTypeDef* huartDst` | `void` | Port - Port DMA setup - Link 4 | global | Ready |
| **MX_DMA_PORT_PORT_LINK5_Init** | `void` | `void` | Port - Port DMA init - Link 5 | global | Ready |
| **MX_DMA_PORT_PORT_LINK5_Setup** | `UART_HandleTypeDef* huartSrc`,`UART_HandleTypeDef* huartDst` | `void` | Port - Port DMA setup - Link 5 | global | Ready |
| **MX_DMA_PORT_PORT_LINK6_Init** | `void` | `void` | Port - Port DMA init - Link 6 | global | Ready |
| **MX_DMA_PORT_PORT_LINK6_Setup** | `UART_HandleTypeDef* huartSrc`,`UART_HandleTypeDef* huartDst` | `void` | Port - Port DMA setup - Link 6 | global | Ready |
| **disableDMAport** | `uint8_t port` | `void` | Disable DMA stream on one of the module ports | global | Ready |
| **disableDMAISR** | `uint8_t port` | `void` | Disable DMA UART interrupts | global | Ready |
| **startDMAport** | `uint8_t port`,`uint8_t size` | `void` | Start a DMA stream on one of the module ports | global | Ready |

## aos_pd_gpio.c
| Routine | Input | Output | Description | Scope | Status | 
| ------- | ----- | ------ | ----------- | ----- | ------ |
| **MX_GPIO_Init** | `void` | `void` | GPIO init and enable GPIO clock | global | Ready |
| **IND_LED_Init** | `void` | `void` | Configure indicator LED | local | Ready |
| **IND_LED_Init** | `void` | `void` | Configure front-end LED | local | Ready |

## aos_pd_usart.c
| Routine | Input | Output | Description | Scope | Status | 
| ------- | ----- | ------ | ----------- | ----- | ------ |
| **MX_UART_Init** | `void` | `void` | USARTs init | global | Ready |
| **MX_USART1_UART_Init** | `void` | `void` | USART1 init | global | Ready |
| **MX_USART2_UART_Init** | `void` | `void` | USART2 init | global | Ready |
| **MX_USART3_UART_Init** | `void` | `void` | USART3 init | global | Ready |
| **MX_USART4_UART_Init** | `void` | `void` | USART4 init | global | Ready |
| **MX_USART5_UART_Init** | `void` | `void` | USART5 init | global | Ready |
| **MX_USART6_UART_Init** | `void` | `void` | USART6 init | global | Ready |
| **MX_USART7_UART_Init** | `void` | `void` | USART7 init | global | Ready |
| **MX_USART8_UART_Init** | `void` | `void` | USART8 init | global | Ready |
| **HAL_UART_MspInit** | `UART_HandleTypeDef* huart` | `void` | Configure USARTs GPIO, NVIC and clock | global | Ready |

## aos_pd_tim.c
| Routine | Input | Output | Description | Scope | Status | 
| ------- | ----- | ------ | ----------- | ----- | ------ |
| **MX_TIM3_Init** | `void` | `void` | TIM3 init function - Front-end LED PWM 16-bit | global | Ready |
| **MX_TIM2_Init** | `void` | `void` | TIM2 init function - Periodic event timebase 32-bit | global | Ready |
| **MX_TIM7_Init** | `void` | `void` | TIM7 init function - 1 usec timebase 16-bit | global | Ready |
| **HAL_TIM_Base_MspInit** | `TIM_HandleTypeDef* htim_base` | `void` | Configure Timers GPIO, NVIC and clock | global | Ready |
| **HAL_TIM_PWM_MspInit** | `TIM_HandleTypeDef* htim_pwm` | `void` | Configure Timers PWM GPIO, NVIC and clock | global | Ready |
| **HAL_TIM_Base_MspDeInit** | `TIM_HandleTypeDef* htim_base` | `void` | Deinit Timers GPIO, NVIC and clock | global | Ready |
| **HAL_TIM_PWM_MspDeInit** | `TIM_HandleTypeDef* htim_pwm` | `void` | Deinit Timers PWM GPIO, NVIC and clock | global | Ready |
| **startMicroDelay** | `uint16_t Delay` | `void` | Load and start micro-second delay counter | global | Ready |
| **startPerEvent** | `uint32_t rateFactor` | `void` | Load and start periodic event counter | global | Ready |

## aos_pd_stm32f0xx_it.c
| Routine | Input | Output | Description | Scope | Status | 
| ------- | ----- | ------ | ----------- | ----- | ------ |
| **HAL_MspInit** | `void` | `void` | Initializes the Global MSP | global | Ready |
| **SysTick_Handler** | `void` | `void` | This function handles System tick timer | global | Ready |
| **nblkTimoutRoutine** | `void` | `void` | Non-blocking timeout processing | local | Ready |
| **DMA1_Ch1_IRQHandler** | `void` | `void` | This function handles DMA1 channel 1 interrupt | global | Ready |
| **DMA1_Ch2_3_DMA2_Ch1_2_IRQHandler** | `void` | `void` | This function handles DMA1 channel 2 to 3 and DMA2 channel 1 to 2 interrupts | global | Ready |
| **DMA1_Ch4_7_DMA2_Ch3_5_IRQHandler** | `void` | `void` | This function handles DMA1 channel 4 to 7 and DMA2 channel 3 to 5 interrupts | global | Ready |
| **TIM7_IRQHandler** | `void` | `void` | This function handles TIM7 global interrupt. (1 usec timebase) | global | Ready |
| **TIM2_IRQHandler** | `void` | `void` | This function handles TIM2 global interrupt. (periodic event timebase) | global | Ready |
| **TIM3_IRQHandler** | `void` | `void` | This function handles TIM3 global interrupt. (Front-end LED PWM) | Ready |
| **USART1_IRQHandler** | `void` | `void` | This function handles USART1 global interrupt (combined with EXTI line 25 interrupt) | global | Ready |
| **USART2_IRQHandler** | `void` | `void` | This function handles USART2 global interrupt (combined with EXTI line 26 interrupt) | global | Ready |
| **USART3_8_IRQHandler** | `void` | `void` | This function handles USART3 to USART8 global interrupts (combined with EXTI line 28 interrupt) | global | Ready |
| **HAL_UART_RxCpltCallback** | `UART_HandleTypeDef *huart` | `void` | Rx Transfer completed callback | global | Ready |

***
# Module Drivers
## aos_md_dbase.c

## aos_md_fe.c

***
# Inter-array Communication
## aos_iac_routing.c

***
# Command Line Parser
## aos_clp.c