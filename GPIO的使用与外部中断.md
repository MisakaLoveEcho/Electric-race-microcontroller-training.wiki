## GPIO的使用与外部中断

### 1.GPIO的使用

​		在cubemx中，点击任意引脚，出来的选项中，可以找到GPIO_Input和GPIO_Output两个对引脚的基本操作

1. GPIO_Output mode：将引脚配置为输出模式，在System Core--GPIO中，可以进行引脚的基本设置，初始电平，GPIO Mode，引脚上下拉，改名等，
    - GPIO Mode：分为Push Pull（推挽输出）与Open Drain（开漏输出）
        - Push Pull（推挽输出）：一般默认使用该模式，可以输出真正的高电平与低电平，不能线与
        - Open Drain（开漏输出）：必须接上拉电阻才能输出高电平，可以线与
    - 引脚上下拉：一般设为No pull-up and no pull-down,因为芯片内部设置上拉下拉都是弱上下拉，有时不稳定，都是采用硬件电路上设计强上下拉。
    - Maximum output Speed（最大输出速度）：只是点个灯什么的LOW即可，如果用作通信最好选择High或Very High
    - 使用函数：
        - `HAL_GPIO_WritePin(GPIOA,GPIO_PIN_11,1);`//设置指定引脚的高低电平，第三个参数值1或GPIO_PIN_SET对应高电平，0或GPIO_PIN_RESET对应低电平
        - `HAL_GPIO_TogglePin(GPIOA,GPIO_PIN_11);`//翻转指定引脚的电平
2. GPIO_Input mode：将引脚配置为输入模式，同上述一样，设为No pull-up and no pull-down。
    - `HAL_GPIO_ReadPin(GPIOA,GPIO_PIN_12);`//读取指定引脚电平，返回0或1

### 2.外部中断

​		在cubemx中，点击任意引脚，出来的选项中，可以找到GPIO_EXTI，即为GPIO的外部中断

1. Cubemx设置

    - 注：引脚号数相同的引脚使用的是同一个中断线，所以只有一个可以配置为外部中断（例如PA0与PB0使用的都是EXTI0中断线，配置PA0就不能再配置PB0了）
    - 在System Core--GPIO中找到刚才选择的引脚进行设置
    - GPIO mode：根据引脚状态选择合适中断模式
        - External Interrput Mode With Rising edge trigger detection：上升沿中断
        - External Interrput Mode With Falling edge trigger detection：下降沿中断
        - External Interrput Mode With Rising/Falling edge trigger detection：上升沿和下降沿都中断
    - 引脚上下拉：同上，会影响中断所选模式
    - 在System Core--NVIC中使能对应EXTI中断，并设置中断优先级

2. 使用函数：

    - `void HAL_GPIO_EXTI_IRQHandler(uint16_t GPIO_Pin);`//外部中断服务函数，发生中断会调用该函数，但是我们不需要关心，HAL已经写好了
    - `void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)`//外部中断回调函数，这是个弱声明函数，需要用户重写，可将中断后要实现的代码写在里面

3. 示例

    ```
    int main(){
    	''''''
    }
    //将用户代码写在外部中断回调函数中
    void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin){
    	if(GPIO_Pin==GPIO_PIN_0){
    		HAL_GPIO_TogglePin(GPIOA,GPIO_PIN_11);//翻转指定引脚的电平
    	}
    	else if(GPIO_Pin==GPIO_PIN_1){
    		HAL_GPIO_TogglePin(GPIOA,GPIO_PIN_12);//翻转指定引脚的电平
    	}
    }
    ```

    
下一节[UART的发送、接收实验](https://github.com/MisakaLoveEcho/Electric-race-microcontroller-training/wiki/UART%E7%9A%84%E5%8F%91%E9%80%81%E3%80%81%E6%8E%A5%E6%94%B6%E5%AE%9E%E9%AA%8C)

[回到Home](https://github.com/MisakaLoveEcho/Electric-race-microcontroller-training/wiki)