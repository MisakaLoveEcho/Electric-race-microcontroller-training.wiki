### STM32简介

1. STM32是由ST公司推出的32位MCU，一般为ARM的Cortex内核，不同型号使用内核不同，其性能、外设、指令集也有所区别，例如：

    |     型号      |    内核    |   主频    |
    | :-----------: | :--------: | :-------: |
    |    F1系列     | Cortex-M3  |    72M    |
    | F4系列/G4系列 | Cortex-M4  | 168M/170M |
    | H7系列/F7系列 | Cortex-M7  | 480M/216M |
    |    G0系列     | Cortex-M0+ |    64M    |

2. 命名规则：

    ![image-20240913173128578](从0开始的STM32G474.assets/image-20240913173128578.png)

3. 现在主流单片机有51单片机（**Intel 8051**架构），stm32、at32、gd32、mspm0、树莓派pico等Cortex内核单片机，esp32、hpm等risc-v内核单片机，还有ti、nxp、英飞凌、adi等公司自己搞得单片机，比较偏门；其中以ARM Cortex内核单片机为市场主流，性能、外设功能强大，资源丰富，但由于给ARM授权费，价格较高，使用RISC-V内核则不需要交授权费，相对便宜一点，但起步晚，生态远不如ARM丰富

4. 国产与非国产之争：由于STM32推出了标准库，不需要读大量寄存器手册，极大降低了单片机编程的门槛，使得其迅速在全世界范围内火爆，而国产单片机刚起步肯定没什么人知道，由于同样使用ARM Cortex内核，国产单片机将卖点定在了与STM32 PIN to PIN的兼容上，代码完全不用改，直接在上面运行，而且比ST的便宜的多，经历了疫情夸张的涨价潮后，现在国内许多厂商开始使用国产单片机替代，使得国产单片机有了一定起色。

5. STM32的优缺点：

    - 优点：强大的性能与稳定性，简单易入门的开发环境，尤其是图形化配置工具CUBEMX与HAL库的推出，又一次大大降低了开发难度，极其丰富的社区资源，几乎到处都是stm32的教程
    - 缺点：价格相比国产较为昂贵（但是比ti便宜），挤牙膏比较严重（性能上已经不如国产了）

### 开发环境介绍

- 软件：Keil+Cubemx+HAL库+Vofa
- 硬件：STM32G474开发板，下载器，USB转TTL（串口调试器）

1. 硬件说明
    - 开发板：任意STM32G431、G474最小系统板都可以，代码上没有区别，只是型号不同，其ROM、RAM、外设数量不同,下面任意一个即可
        - [原装STM32G431CBU6 ARM Cortex-M4 STM32G4核心板mini开发板模块-淘宝网 (taobao.com)](https://item.taobao.com/item.htm?from=cart&id=808254895467&pisk=fBks32aluNb_lKOwNiKUOb-8v_wjhq9yhiZxqmBNDReTl-ij2SB2sRPbh2UEQPoaBrwjc0FxuroNjX0r2Okws-WbI-2vzUJyUcogn-HAhqkPSyE0qKWOBSpXAB1DzUJyhCILhFTrgUD_KkE72-ETMSIpAlqPk-FTHyKQDo7OMO3vADU30OBA6PIdvlquX-BYHMFL4uQAXlUA9wU3D-CxpT6QDCZ-fHUwac_HyqmTRTindld8rL4dHlH3X5MxYyiEYvZ_1zFCiPMSB2oxQAVHPaemYbgjMqAPtRix6RErjd6QechEhkk20satSviKIWsPU-Gt5jFoOLfu6Sas9AFCDtn3pPV-GVT1sPhZR7qL9i9uY4zKjAhBmwntzPwTvWJJVDFxTAVoQeB_ebmaQj3Da62sDfeC43XzPPcNGMNlhkayAH1ciBMsi8nomwWY6kq6zHtCSsVTxkayAH1ci5E3f0-BANfc.&spm=a1z0d.6639537%2F202406.item.d808254895467.a04d7484v0xA0X)](https://item.taobao.com/item.htm?from=cart&id=808254895467&pisk=fBks32aluNb_lKOwNiKUOb-8v_wjhq9yhiZxqmBNDReTl-ij2SB2sRPbh2UEQPoaBrwjc0FxuroNjX0r2Okws-WbI-2vzUJyUcogn-HAhqkPSyE0qKWOBSpXAB1DzUJyhCILhFTrgUD_KkE72-ETMSIpAlqPk-FTHyKQDo7OMO3vADU30OBA6PIdvlquX-BYHMFL4uQAXlUA9wU3D-CxpT6QDCZ-fHUwac_HyqmTRTindld8rL4dHlH3X5MxYyiEYvZ_1zFCiPMSB2oxQAVHPaemYbgjMqAPtRix6RErjd6QechEhkk20satSviKIWsPU-Gt5jFoOLfu6Sas9AFCDtn3pPV-GVT1sPhZR7qL9i9uY4zKjAhBmwntzPwTvWJJVDFxTAVoQeB_ebmaQj3Da62sDfeC43XzPPcNGMNlhkayAH1ciBMsi8nomwWY6kq6zHtCSsVTxkayAH1ci5E3f0-BANfc.&spm=a1z0d.6639537%2F202406.item.d808254895467.a04d7484v0xA0X)
        - [[STM32G474RET6 开发板 最小系统 STM32G474 核心板-淘宝网 (taobao.com)](https://item.taobao.com/item.htm?id=752899730368&pisk=f7UDunVp_ooXzMdgTU0fXKIUHOsJhKgs1RLtBVHN4YkWkR3xWYJrTXTw7EkwauVQIxC1cqEoI8yo3EUtk5yut-qvHZMvsRVseRLTMPqWSWN_ksgOGqNj5VWdpw3gGSg_XCsYErvyafVy7n-VJjPYuVWdpNfcVp0I7lULoWgbrxiFSBllAP1movvDR7nmnTHqLSk4MSUPxmtbiYcrZzl0ZvPV1F8arjm0Wgkxu4mYbWiQkr7MPqF344lLGZYo8Sl3HYeF8U0zw7ytAu66J0wuSDaqcC5rUr2ulqyAbe2noRmUu0AwWSujn4cz81KIezDYQrmP9emtzynEuuI5Hc3mtRzbnCYaL7FLl0aGKLk_DXgr9S_Dr2Pq_gJe4H78yFGP6z-6fmlSZvh4yPAh9EKN__fkAliqNXDdZ_x6fmlSZvClZH6s0bGnp&spm=a21xtw.29178619.product_shelf.3.3a25636a3zaPYD&skuId=5188896048290)](https://item.taobao.com/item.htm?id=752899730368&pisk=f7UDunVp_ooXzMdgTU0fXKIUHOsJhKgs1RLtBVHN4YkWkR3xWYJrTXTw7EkwauVQIxC1cqEoI8yo3EUtk5yut-qvHZMvsRVseRLTMPqWSWN_ksgOGqNj5VWdpw3gGSg_XCsYErvyafVy7n-VJjPYuVWdpNfcVp0I7lULoWgbrxiFSBllAP1movvDR7nmnTHqLSk4MSUPxmtbiYcrZzl0ZvPV1F8arjm0Wgkxu4mYbWiQkr7MPqF344lLGZYo8Sl3HYeF8U0zw7ytAu66J0wuSDaqcC5rUr2ulqyAbe2noRmUu0AwWSujn4cz81KIezDYQrmP9emtzynEuuI5Hc3mtRzbnCYaL7FLl0aGKLk_DXgr9S_Dr2Pq_gJe4H78yFGP6z-6fmlSZvh4yPAh9EKN__fkAliqNXDdZ_x6fmlSZvClZH6s0bGnp&spm=a21xtw.29178619.product_shelf.3.3a25636a3zaPYD&skuId=5188896048290)
        - [[STM32G474VET6 开发板 最小系统 STM32G474 核心板-淘宝网 (taobao.com)](https://item.taobao.com/item.htm?from=cart&id=774519107363&pisk=fyKI3Of0aWVBfSuEl8HN5EkABrsWPQiqV86JnLEUeMIdNg9WHaEr-M75VCCwY6JFv_sWFKQJa_JUKFA2Hk-E-gr5xgj-gjoq0pJhqgK8VQ-4tOBVp0rdpTnSCVaogjoqV2eOVXG2zjxCzOBfHgBdyaetC9XbpgQd2lH1eTPLykd-CdCGUkE8J6eTB9XcpgELvOEOU96dwkCLW1CGegF-pgZ1e26vdACEupNix2911uEbn9_L4p4z4u7ApwtJ316NQh6CRsQ_r6tXvCJJYHbiGSIkQEOWyQ04SM9JJMB2KDZ1DpLwVO-rUz1pth99xNw40gTpOUQD5m4cJa1BWHQ_eupGX6bvPBGQ-6Le1ZXOW8icQI59KHLsE5ppg6sdBNoxhdQJ7HbDYfECDEvFYUdouPjBeeI14YqVG6YUPR_0VO1qCAaurVtBripDE5rRJOXIgAM_tzbdIO1qCAaurwBGdKksCW4l.&skuId=5300776629520&spm=a1z0d.6639537%2F202406.item.d774519107363.a04d7484v0xA0X)](https://item.taobao.com/item.htm?from=cart&id=774519107363&pisk=fyKI3Of0aWVBfSuEl8HN5EkABrsWPQiqV86JnLEUeMIdNg9WHaEr-M75VCCwY6JFv_sWFKQJa_JUKFA2Hk-E-gr5xgj-gjoq0pJhqgK8VQ-4tOBVp0rdpTnSCVaogjoqV2eOVXG2zjxCzOBfHgBdyaetC9XbpgQd2lH1eTPLykd-CdCGUkE8J6eTB9XcpgELvOEOU96dwkCLW1CGegF-pgZ1e26vdACEupNix2911uEbn9_L4p4z4u7ApwtJ316NQh6CRsQ_r6tXvCJJYHbiGSIkQEOWyQ04SM9JJMB2KDZ1DpLwVO-rUz1pth99xNw40gTpOUQD5m4cJa1BWHQ_eupGX6bvPBGQ-6Le1ZXOW8icQI59KHLsE5ppg6sdBNoxhdQJ7HbDYfECDEvFYUdouPjBeeI14YqVG6YUPR_0VO1qCAaurVtBripDE5rRJOXIgAM_tzbdIO1qCAaurwBGdKksCW4l.&skuId=5300776629520&spm=a1z0d.6639537%2F202406.item.d774519107363.a04d7484v0xA0X)
        - 后期我会教你们画最小系统板的PCB，我那里也有画好的，可以给你们直接打板，但是不太好焊
        - 注：
            1. 强烈不推荐使用F103：性能低，内存小，十几年的老东西了，就应该呆在棺材里
            2. 强烈不推荐使用F407：性能没问题，但是模拟外设不如G4系列
            3. 学习的时候都可以用，但是做题目必须使用G4，可以先买个最便宜的G4学习用，后面一步到位选择G474VET6，性能、外设、引脚、内存绝对够用
    - 下载器（叫烧录器，调试器都可以）：将写好的代码下载到单片机里的东西，过去有使用串口下载的单片机，但我们一般使用专门的下载器，使用SWD或JTAG接口，常用SWD接口，三根线即可下载（SWCLK、SWDIO、GND），下面的下载器选择一个即可
        - [[PowerWriter PWLINK2创芯工坊STM32替代stlink仿真调试DAP下载器-淘宝网 (taobao.com)](https://item.taobao.com/item.htm?from=cart&id=675067753017&pisk=fbDK3xwVEFYHgCIO6_OgEeKacs-i9YnEX2ofEz4hNV3tP4ElE0aue43-yyVW8JD-W4g8qTmSEuM8LAchEyYUe0g0eEYDnKmEY7yWoEY8y3pLhuz5FaqC11g35IBwnKmEXMqBmc9D49dego15F4NQ15ZU5a17V4wsfkz1du6QVNtT7uw7VyaWCPZUAa_QO4115oq5Nw6QAPi_qoy7P4wSpaRLWMZOebT2HPIkYQsfcAE6zripZtEnpkHbkDMds1xzvWUjAPLxTEGY10P-UgW8RDGqzogCREVEVf3Tv8pGO-itNqEZdKbLbXmsmPiA4ToUpjHYdXLN_J0KCRMIMg6SXJUUwvVOJFUjLcM4C5vXDcMZ-Dktqg97jq4sYvwJhnyLdywTbYYNdzhsNvVUUwT0T0GtWkef4wHmHDHlorElOhKOa_PQbHG5agUOgSC7XrxLv_5zNlrTohKOa_PQblUDvwCPa7ZN.&skuId=4858142189892&spm=a1z0d.6639537%2F202406.item.d675067753017.a04d7484v0xA0X)](https://item.taobao.com/item.htm?from=cart&id=675067753017&pisk=fbDK3xwVEFYHgCIO6_OgEeKacs-i9YnEX2ofEz4hNV3tP4ElE0aue43-yyVW8JD-W4g8qTmSEuM8LAchEyYUe0g0eEYDnKmEY7yWoEY8y3pLhuz5FaqC11g35IBwnKmEXMqBmc9D49dego15F4NQ15ZU5a17V4wsfkz1du6QVNtT7uw7VyaWCPZUAa_QO4115oq5Nw6QAPi_qoy7P4wSpaRLWMZOebT2HPIkYQsfcAE6zripZtEnpkHbkDMds1xzvWUjAPLxTEGY10P-UgW8RDGqzogCREVEVf3Tv8pGO-itNqEZdKbLbXmsmPiA4ToUpjHYdXLN_J0KCRMIMg6SXJUUwvVOJFUjLcM4C5vXDcMZ-Dktqg97jq4sYvwJhnyLdywTbYYNdzhsNvVUUwT0T0GtWkef4wHmHDHlorElOhKOa_PQbHG5agUOgSC7XrxLv_5zNlrTohKOa_PQblUDvwCPa7ZN.&skuId=4858142189892&spm=a1z0d.6639537%2F202406.item.d675067753017.a04d7484v0xA0X)：本质上是DPALink，因为是ARM开源的下载器，几乎所有的ARM Cortex内核单片机都可以使用，许多第三方出的Link都是基于DAPLink的，而且链接里的Link还带串口
        - [[JLink EDU JLINK V10升级JLINK V11 V12 ARM STM32烧录下载仿真器-淘宝网 (taobao.com)](https://item.taobao.com/item.htm?_u=d204pbig558de9&id=627206051938&spm=a1z09.2.0.0.71472e8di45YOS)](https://item.taobao.com/item.htm?_u=d204pbig558de9&id=627206051938&spm=a1z09.2.0.0.71472e8di45YOS)：盗版的Jlink，是Segger公司推出的下载器，堪称蓝星最强下载器，速度快，调试功能十分强大，对各种单片机支持非常好，它自己出的调试软件里可以做到无限断点，总之就是很强。但价格昂贵，正版要几千块，盗版也要几百块，如果你恰好财力雄厚，可以买一个。
        - 注：强烈推荐买第一个DPALink，9块9包邮，还带串口，速度也不慢
    - USB转TTL（串口调试器）：单片机与电脑通信的桥梁，调试常用，可以单独买，但是如果买了上面的DPALink就不用买了，他已经自带了
        - 连接方式：TX->RX,RX->TX
        - 有些开发板上有个CH340的芯片，相当于把USB转TTL集成在开发板上了，使用USB接口插上就能用，也不需要外接串口调试器了
2. 开发环境介绍
    - Keil5：Keil提供了包括C编译器、宏汇编、链接器、库管理和一个功能强大的仿真调试器等在内的完整开发方案，是每一个嵌入式开发人员都要会的软件。代码编写、代码下载、调试都可以使用keil一条龙服务完成，其特点如下
        - 支持超多种类单片机，几乎只要是ARM的都可以用
        - 自带的AC6编译器速度快，编译出来代码体积应该是业界最小的
        - 可以直接在里面下载各种第三方库
        - 支持下载器种类超多
        - debug功能强悍，变量可以实时刷新
        - 界面复古，编辑器功能很烂，代码跳转依托，编译只能单线程，速度远不如GCC等现代编译器多线程编译快
    - cubemx：ST推出的图形化配置工具，支持STM32所有的型号，点点点就可以将各种外设、时钟的初始化搞定，然后生成MDK（Keil）的代码，而且支持许多第三方库如USB、Freertos等；
        - 注：使用cubemx生成的代码只有HAL库或者LL库，没有标准库
    - HAL库：ST为自家MCU推出的库函数，相比标准库，HAL的封装程度更高、使用起来更简单，易于入门，但是相对较为臃肿（但这不是我们该考虑的），所以他又推出了LL库，极为简洁，基本上是直接操作寄存器，但是涉及函数太多，使用起来比较麻烦，有兴趣的可以学一下。
        - 注：我会强制要求你使用HAL库，理由如下
            1. ST已经停止对标准库的支持了，现在主流是HAL库，且ST新推出的器件H7，G4系列是没有标准库的，学过标准库的就不要抱着你那个标准库不放了
            2. HAl库简单，易于入门
            3. 可以配合cubemx进行快速开发
            4. 标准库我也看不懂，出问题了没办法给你提供帮助
    - vofa+：这是一个串口调试助手，最主要的特点是可以画曲线，对我们测量组看波形十分有用