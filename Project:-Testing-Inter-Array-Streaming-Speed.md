##Table of Contents
**[Project Description](#project-description)**  
**[Results](#results)**   
**[How to run?](#how-to-run?)**  

***

## Project Description
This project creates a simple benchmark to test the maximum speed of inter-array DMA streams. The following configuration is used: 5 x HO02R0 modules connected to each other in a ring shape. The pentagon module is not used in the experiment.

![connection](https://github.com/OUWECAD/MOWE/blob/master/Documentation/Images/proj_speed_test_1.png)

The module connected to PC is `#001` and the rest are numbered counter-clockwise. Module `#001` conducts three successive speed tests. 10, 100, and 1000 random bytes are generated in the tests, respectively, and sent out to the next module. Each module receives the data and streams it out directly to the next one until the data arrives back at module `#001`. Received data is then compared with the transmitted one and bit error rate (BER) and datarate are calculated. All USARTS are set to the same baudrate and the results are printed out to port **P1** in module `#001` using the default CLP baudrate (115200).

## Results
   
(USART oversampling by 16)                                                                                                                                                                                                                                         
First test:                                                                                                                                                    
10 random bytes. MCU SYSCLK = **48000000 Hz**. USART Baudrate = **921600**.                                                                                            
BER = 0.000%. Datarate = **701754.375 bps**.                                                                                                                                                                                          
Second test:                                                                                                                                                  
100 random bytes. MCU SYSCLK = **48000000 Hz**. USART Baudrate = **921600**.                                                                                          
BER = 0.000%. Datarate = **675675.688 bps**.                                                                                                                                                                              
Third test:                                                                                                                                                   1000 random bytes. MCU SYSCLK = **48000000 Hz**. USART Baudrate = **921600**.                                                                                      BER = 0.000%. Datarate = **677736.375 bps**.                                                                                                                                                                                        
==============================================================================
(USART oversampling by 16)                                                                          
First test:
10 random bytes. MCU SYSCLK = 48000000 Hz. USART Baudrate = 3000000.                                                                                           
BER = 0.000%. Datarate = 2000000.000 bps.
Second test:                                                                                                                                                 
100 random bytes. MCU SYSCLK = 48000000 Hz. USART Baudrate = 3000000.                                                                                          
BER = 0.000%. Datarate = 2133333.250 bps.
Third test:                                                                                                                                                   
1000 random bytes. MCU SYSCLK = 48000000 Hz. USART Baudrate = 3000000.                                                                                        
BER = 0.000%. Datarate = 2192381.500 bps.                                                                                                                                                                                                    
=================================================================================                                                   
(USART oversampling by 8)                                                                               
First test:
10 random bytes. MCU SYSCLK = 48000000 Hz. USART Baudrate = 6000000.                                                                                           
BER = 0.000%. Datarate = 2758620.750 bps.                                                                                                                                                                                           
Second test:
100 random bytes. MCU SYSCLK = 48000000 Hz. USART Baudrate = 6000000.                                                                                         
BER = 0.000%. Datarate = 3162055.250 bps.                                                                                                                                                                                           
Third test:
1000 random bytes. MCU SYSCLK = 48000000 Hz. USART Baudrate = 6000000.                                                                                        
BER = 0.000%. Datarate = 3294893.000 bps.                                                                                                                                                                                                      
================================================================================  
                                                 
## How to run?