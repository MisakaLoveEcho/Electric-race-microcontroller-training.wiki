# 认识STM32G474
1. Arm 32-bit Cortex-M4 内核CPU并带有FPU,主频最高170MHZ
2. 供电电压为1.71 V to 3.6 V
3. Clock management
   - 4-48MHZ的外部晶振
   - 16MHZ带PLL的内部时钟或32MHZ的内部时钟
# G474外设资源
1. 16-channel DMA controller
2. 5 x 12bitADC：最高4MHZ时钟下分辨率无损失，Single-ended（单端） and differential（差分） mode inputs
   - ADC的测量范围取决于VSSA和VREF+引脚，若VSSA接地，VREF+接3.3v供电，则测量范围是0-3.3v
   - ADC的值在0-4096（12bit分辨率），将0-3.3v电压平分为4096份
3. 7 x 12-bit DAC channels：将数字信号转换为模拟电压信号输出
   - 3 x buffered external channels 1 MSPS
   - 4 x unbuffered internal channels 15 MSPS
4. 7 x rail-to-rail comparators（比较器）
5. 6 x operational（运放）
   - 15 MHz bandwidth
   - Rail-to-rail input/output
   - PGA 同向固定放大增益 2, 4, 8, 16, 32 or 64 or 反向放大增益 -1, -3, -7, -15, -31 or -63
6. 17个timers（定时器）
   - 2个高级定时器（TIM1, TIM8）
   - 6个通用定时器（TIM2, TIM3, TIM4, TIM15, TIM16,TIM17）
   - 2个基本定时器（TIM6 and TIM7）
7. 4个I2C，4个SPI，5个USART+1个低功耗USART，3个CANFD，1个USB(只能作为从设备)



