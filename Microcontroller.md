# Microcontroller

## ARM
Microcontroller used in a project is **STM32F103RBT6** on the **Nucleo** board. He is responsible for reading a voltage changes from voltage divider due to water presence in the isolation, convert them and send through **UART** to Raspberry PI 4, where **OPC UA** server is running. Logic is implemented in **C++**. 

## IDE and Libraries
Integrated Development Environment used for developing STM32 sub-project was **System** **Workbench**. Libraries used for a project was standard CMSIS library from ARM and HAL library from STM32, however no code generators like STM32 Cube were used in order to increase readability of a code.  

## Logic
Wire from voltage divider is shorted with **ADC1** **Channel0**, which is read by one of the **DMA** channels (first one) and put directly beyond processor awareness into 16 bits variable. In the same time  value is lined up in a 20 elements queue and average from 20 readouts is calculated. Current readout with mean are converted and prepared according to designed protocol:  

NAME VALUE CONVERT UNIT \r\n  
for example:  
*ADC_CH1 1906 1.536 Volts \r\n*  
*ADC_CH1_MEAN 2220 1.789 Volts \r\n*

Subsequently message with prepared value and mean is sent through UART with the help of second DMA channel. 

Explained logic is performed every second. For more details, check out a code itself, or have a look at a microcontroller/dox directory. 