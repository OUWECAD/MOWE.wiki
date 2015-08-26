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

## aos_pd_usart.c

## aos_pd_tim.c

## aos_pd_stm32f0xx_it.c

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