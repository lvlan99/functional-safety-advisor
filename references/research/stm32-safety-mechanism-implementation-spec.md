# STM32安全机制实现规范

**文档版本**：1.0
**创建日期**：2026-07-23
**适用标准**：IEC 61508-2:2010 / GB/T 20438.2-2017
**目标SIL**：SIL2
**适用MCU**：STM32系列（F4/F7/H7/L5等）

---

## 目录

1. [文档概述](#1-文档概述)
2. [安全机制总览](#2-安全机制总览)
3. [双看门狗实现](#3-双看门狗实现)
4. [ECC内存保护实现](#4-ecc内存保护实现)
5. [时钟监控实现](#5-时钟监控实现)
6. [电源监控实现](#6-电源监控实现)
7. [程序流监控实现](#7-程序流监控实现)
8. [通信完整性保护](#8-通信完整性保护)
9. [安全机制集成](#9-安全机制集成)
10. [验证测试](#10-验证测试)

---

## 1. 文档概述

### 1.1 目的

本文档定义STM32微控制器上安全机制的实现规范，确保：
- 所有安全机制按照IEC 61508-2要求配置
- 安全机制能够提供足够的诊断覆盖率（DC）
- 安全机制的实现符合SIL2的系统性失效控制要求
- 安全机制经过验证测试

### 1.2 适用范围

**适用MCU型号**：
```
□ STM32F4系列（Cortex-M4）
□ STM32F7系列（Cortex-M7）
□ STM32H7系列（Cortex-M7，双核）
□ STM32L5系列（Cortex-M33，TrustZone）
□ 其他：___________________
```

**适用安全功能**：
- STO（Safe Torque Off）
- SS1（Safe Stop 1）
- 其他安全功能

### 1.3 安全机制分类

```
安全机制分为三类：

1. 硬件安全机制（由MCU硬件实现）
   - 双看门狗（IWDG + WWDG）
   - ECC（内存纠错）
   - 时钟监控
   - 电源监控
   - 锁步核（双核MCU）

2. 软件安全机制（由软件实现）
   - 程序流监控
   - 堆栈监控
   - 内存保护（MPU）
   - 通信CRC校验

3. 系统级安全机制（跨MCU）
   - 交叉监控
   - 冗余表决
   - 心跳检测
```

---

## 2. 安全机制总览

### 2.1 STM32安全机制清单

**基于STM32 Safety Manual**：

| 安全机制 | 类型 | 检测的故障模式 | DC贡献 | 实现复杂度 | SIL2适用性 |
|---------|------|---------------|--------|-----------|-----------|
| **独立看门狗（IWDG）** | 硬件 | CPU死锁、程序跑飞 | 40-50% | 低 | ? 推荐 |
| **窗口看门狗（WWDG）** | 硬件 | 程序执行超时 | 20-30% | 低 | ? 推荐 |
| **ECC（Flash）** | 硬件 | Flash单bit/双bit错误 | 30-40% | 中 | ? 推荐 |
| **ECC（RAM）** | 硬件 | RAM单bit/双bit错误 | 20-30% | 中 | ? 推荐 |
| **时钟监控** | 硬件 | 晶振失效、PLL失效 | 10-20% | 低 | ? 推荐 |
| **电源监控** | 硬件 | 电压过低/过高 | 10-15% | 低 | ? 推荐 |
| **程序流监控** | 软件 | 程序执行顺序错误 | 15-25% | 中 | ? 推荐 |
| **堆栈监控** | 软件 | 堆栈溢出 | 10-15% | 中 | △ 可选 |
| **MPU** | 硬件/软件 | 内存访问违规 | 10-20% | 高 | △ 可选 |
| **CRC校验** | 软件 | 数据/程序错误 | 10-15% | 低 | ? 推荐 |

**SIL2要求**：
- 总SFF ≥ 60%（HFT=0，B类元件）
- 以上安全机制组合通常可以达到SFF = 80-90%

### 2.2 安全机制配置建议

**SIL2推荐配置（最小配置）**：
```
必需安全机制：
? 独立看门狗（IWDG）
? 窗口看门狗（WWDG）
? 时钟监控
? 电源监控
? 程序流监控
? CRC校验

预期SFF：70-80%
```

**SIL2推荐配置（优化配置）**：
```
必需安全机制：
? 独立看门狗（IWDG）
? 窗口看门狗（WWDG）
? ECC（Flash + RAM）
? 时钟监控
? 电源监控
? 程序流监控
? 堆栈监控
? CRC校验

预期SFF：85-90%
```

---

## 3. 双看门狗实现

### 3.1 双看门狗架构

```
┌─────────────────────────────────────────┐
│         双看门狗架构                     │
├─────────────────────────────────────────┤
│                                         │
│  ┌──────────────┐    ┌──────────────┐  │
│  │  独立看门狗   │    │  窗口看门狗   │  │
│  │  (IWDG)      │    │  (WWDG)      │  │
│  │              │    │              │  │
│  │ ? 独立时钟   │    │ ? 主时钟     │  │
│  │ ? 独立运行   │    │ ? 窗口时间   │  │
│  │ ? 超时复位   │    │ ? 提前警告   │  │
│  └──────────────┘    └──────────────┘  │
│         ▲                    ▲          │
│         │                    │          │
│         └────────┬───────────┘          │
│                  │                      │
│            ┌─────┴─────┐               │
│            │  MCU复位   │               │
│            └───────────┘               │
│                                         │
└─────────────────────────────────────────┘
```

### 3.2 独立看门狗（IWDG）实现

#### 3.2.1 IWDG配置

```c
/**
 * @brief  独立看门狗（IWDG）配置
 * @note   用于检测CPU死锁和程序跑飞
 * @param  None
 * @retval None
 */
void IWDG_Config(void) {
    // 1. 使能IWDG写访问
    IWDG_WriteAccessCmd(IWDG_WriteAccess_Enable);
    
    // 2. 配置预分频器
    // LSI时钟频率：32kHz（典型值）
    // 预分频器：64
    // IWDG时钟频率 = 32kHz / 64 = 500Hz
    IWDG_SetPrescaler(IWDG_Prescaler_64);
    
    // 3. 配置重装载值
    // 目标超时时间：300ms
    // 重装载值 = 500Hz × 0.3s = 150
    // 实际范围：0-0xFFF（12位）
    IWDG_SetReload(150);
    
    // 4. 重装载计数器
    IWDG_ReloadCounter();
    
    // 5. 使能IWDG
    IWDG_Enable();
    
    // 6. 记录配置
    System_Log("IWDG configured: timeout=300ms, clock=LSI 32kHz");
}

/**
 * @brief  喂狗（IWDG）
 * @note   必须在每个主循环末尾调用
 * @param  None
 * @retval None
 */
void IWDG_Feed(void) {
    // 重装载计数器
    IWDG_ReloadCounter();
    
    // 更新喂狗时间戳
    g_iwdg_feed_time = System_GetTime();
}
```

#### 3.2.2 IWDG超时处理

```c
/**
 * @brief  IWDG超时中断处理
 * @note   当IWDG超时时触发（如果使能了中断）
 * @param  None
 * @retval None
 */
void IWDG_Timeout_Handler(void) {
    // 1. 关闭中断
    __disable_irq();
    
    // 2. 记录故障
    Fault_Log_t fault;
    fault.fault_type = FAULT_IWDG_TIMEOUT;
    fault.timestamp = System_GetTime();
    fault.system_state = System_GetState();
    Fault_Log_Write(&fault);
    
    // 3. 激活安全状态（STO）
    STO_Deactivate();
    
    // 4. 通知主控MCU
    Communication_SendFault(FAULT_IWDG_TIMEOUT);
    
    // 5. 进入安全状态
    while(1) {
        LED_Fault_On();
    }
}
```

### 3.3 窗口看门狗（WWDG）实现

#### 3.3.1 WWDG配置

```c
/**
 * @brief  窗口看门狗（WWDG）配置
 * @note   用于监控程序执行时间
 * @param  None
 * @retval None
 */
void WWDG_Config(void) {
    // 1. 使能WWDG时钟
    RCC_APB1PeriphClockCmd(RCC_APB1Periph_WWDG, ENABLE);
    
    // 2. 计算WWDG时钟频率
    // PCLK1 = 42MHz（STM32F4 @ 168MHz）
    // WWDG时钟 = PCLK1 / 4096 / 8 = 42MHz / 32768 = 1281Hz
    
    // 3. 配置窗口值
    // 窗口时间：100ms
    // 计数器：127（最大值）
    // 窗口值：64（最小允许值）
    // 实际窗口时间 = (127 - 64 + 1) / 1281 = 63 / 1281 = 49ms
    
    WWDG_SetWindowValue(64);
    
    // 4. 配置计数器
    // 超时时间：127 / 1281 = 99ms ≈ 100ms
    WWDG_Enable(127);
    
    // 5. 使能WWDG中断
    WWDG_EnableIT();
    
    // 6. 配置NVIC
    NVIC_InitTypeDef NVIC_InitStructure;
    NVIC_InitStructure.NVIC_IRQChannel = WWDG_IRQn;
    NVIC_InitStructure.NVIC_IRQChannelPreemptionPriority = 0;
    NVIC_InitStructure.NVIC_IRQChannelSubPriority = 0;
    NVIC_InitStructure.NVIC_IRQChannelCmd = ENABLE;
    NVIC_Init(&NVIC_InitStructure);
    
    // 7. 记录配置
    System_Log("WWDG configured: timeout=100ms, window=49ms");
}

/**
 * @brief  喂狗（WWDG）
 * @note   必须在窗口期内调用
 * @param  None
 * @retval None
 */
void WWDG_Feed(void) {
    // 检查计数器是否在窗口内
    if(WWDG_GetCounter() < WWDG_GetWindowValue()) {
        // 错误：在窗口期外喂狗
        Fault_Log(FAULT_WWDG_FEED_OUTSIDE_WINDOW);
    }
    
    // 重装载计数器
    WWDG_SetCounter(127);
    
    // 更新喂狗时间戳
    g_wwdg_feed_time = System_GetTime();
}
```

#### 3.3.2 WWDG中断处理

```c
/**
 * @brief  WWDG中断处理
 * @note   当WWDG接近超时时触发（提前警告）
 * @param  None
 * @retval None
 */
void WWDG_IRQHandler(void) {
    // 1. 清除中断标志
    WWDG_ClearFlag();
    
    // 2. 记录警告
    Fault_Log(FAULT_WWDG_EARLY_WARNING);
    
    // 3. 检查是否能够及时喂狗
    if(System_GetTime() - g_wwdg_feed_time > 50) {
        // 喂狗间隔过长，可能有问题
        Fault_Log(FAULT_WWDG_FEED_INTERVAL_TOO_LONG);
    }
    
    // 4. 喂狗
    WWDG_SetCounter(127);
}
```

### 3.4 双看门狗配置检查清单

```
□ IWDG配置
  □ 预分频器配置正确
  □ 重装载值计算正确
  □ 超时时间满足要求（200-500ms）
  □ 独立时钟源（LSI/LSE）
  □ 喂狗策略正确（每个循环末尾）

□ WWDG配置
  □ 窗口值配置正确
  □ 计数器配置正确
  □ 超时时间满足要求
  □ 窗口期喂狗策略正确
  □ 提前警告中断使能

□ 双看门狗协同
  □ IWDG和WWDG独立运行
  □ 不互相依赖
  □ 任一看门狗超时都触发安全状态
  □ 喂狗顺序正确（先WWDG后IWDG）

□ 看门狗超时处理
  □ 超时后进入安全状态
  □ 故障代码正确记录
  □ 通知主控MCU
  □ 保持安全状态（不复位）
```

---

## 4. ECC内存保护实现

### 4.1 ECC配置

#### 4.1.1 Flash ECC配置

```c
/**
 * @brief  Flash ECC配置
 * @note   用于检测和纠正Flash单bit错误
 * @param  None
 * @retval None
 */
void Flash_ECC_Config(void) {
    // 1. 使能Flash ECC
    // STM32F7/H7支持Flash ECC
    FLASH_ECC_Enable();
    
    // 2. 配置ECC中断
    NVIC_InitTypeDef NVIC_InitStructure;
    NVIC_InitStructure.NVIC_IRQChannel = FLASH_ECC_IRQn;
    NVIC_InitStructure.NVIC_IRQChannelPreemptionPriority = 1;
    NVIC_InitStructure.NVIC_IRQChannelSubPriority = 0;
    NVIC_InitStructure.NVIC_IRQChannelCmd = ENABLE;
    NVIC_Init(&NVIC_InitStructure);
    
    // 3. 使能ECC中断
    FLASH_ECC_IT_Enable();
    
    // 4. 记录配置
    System_Log("Flash ECC enabled");
}

/**
 * @brief  Flash ECC中断处理
 * @param  None
 * @retval None
 */
void FLASH_ECC_IRQHandler(void) {
    // 1. 读取ECC状态
    FLASH_ECC_Status_t ecc_status = FLASH_GetECC_Status();
    
    // 2. 处理ECC错误
    if(ecc_status == FLASH_ECC_SINGLE_BIT_ERROR) {
        // 单bit错误：已自动纠正
        Fault_Log(FAULT_FLASH_ECC_SINGLE_BIT);
        
        // 记录错误地址
        uint32_t error_address = FLASH_GetECC_ErrorAddress();
        System_Log("Flash ECC single bit error at 0x%08X", error_address);
        
    } else if(ecc_status == FLASH_ECC_DOUBLE_BIT_ERROR) {
        // 双bit错误：无法纠正
        Fault_Log(FAULT_FLASH_ECC_DOUBLE_BIT);
        
        // 记录错误地址
        uint32_t error_address = FLASH_GetECC_ErrorAddress();
        System_Log("Flash ECC double bit error at 0x%08X", error_address);
        
        // 触发安全状态
        Fault_Handler(FAULT_FLASH_ECC_DOUBLE_BIT);
    }
    
    // 3. 清除中断标志
    FLASH_ClearECC_Flag();
}
```

#### 4.1.2 RAM ECC配置

```c
/**
 * @brief  RAM ECC配置
 * @note   用于检测和纠正RAM单bit错误
 * @param  None
 * @retval None
 */
void RAM_ECC_Config(void) {
    // 1. 使能RAM ECC
    // STM32H7支持RAM ECC
    RAM_ECC_Enable();
    
    // 2. 配置ECC中断
    NVIC_InitTypeDef NVIC_InitStructure;
    NVIC_InitStructure.NVIC_IRQChannel = RAM_ECC_IRQn;
    NVIC_InitStructure.NVIC_IRQChannelPreemptionPriority = 1;
    NVIC_InitStructure.NVIC_IRQChannelSubPriority = 0;
    NVIC_InitStructure.NVIC_IRQChannelCmd = ENABLE;
    NVIC_Init(&NVIC_InitStructure);
    
    // 3. 使能ECC中断
    RAM_ECC_IT_Enable();
    
    // 4. 记录配置
    System_Log("RAM ECC enabled");
}

/**
 * @brief  RAM ECC中断处理
 * @param  None
 * @retval None
 */
void RAM_ECC_IRQHandler(void) {
    // 1. 读取ECC状态
    RAM_ECC_Status_t ecc_status = RAM_GetECC_Status();
    
    // 2. 处理ECC错误
    if(ecc_status == RAM_ECC_SINGLE_BIT_ERROR) {
        // 单bit错误：已自动纠正
        Fault_Log(FAULT_RAM_ECC_SINGLE_BIT);
        
        // 记录错误地址
        uint32_t error_address = RAM_GetECC_ErrorAddress();
        System_Log("RAM ECC single bit error at 0x%08X", error_address);
        
    } else if(ecc_status == RAM_ECC_DOUBLE_BIT_ERROR) {
        // 双bit错误：无法纠正
        Fault_Log(FAULT_RAM_ECC_DOUBLE_BIT);
        
        // 记录错误地址
        uint32_t error_address = RAM_GetECC_ErrorAddress();
        System_Log("RAM ECC double bit error at 0x%08X", error_address);
        
        // 触发安全状态
        Fault_Handler(FAULT_RAM_ECC_DOUBLE_BIT);
    }
    
    // 3. 清除中断标志
    RAM_ClearECC_Flag();
}
```

### 4.2 ECC使用注意事项

```c
// 重要注意事项：

// 1. ECC只保护特定内存区域
//    - Flash ECC：通常保护整个Flash
//    - RAM ECC：通常保护特定RAM区域（如：安全相关变量）

// 2. ECC需要额外的RAM
//    - 每个数据块需要额外的ECC位
//    - 例如：32位数据需要7位ECC

// 3. ECC初始化
//    - 上电时，RAM内容不确定
//    - 需要初始化RAM ECC
void RAM_ECC_Init(void) {
    // 清零所有RAM
    memset((void*)0x20000000, 0, 0x20000);
    
    // 使能ECC
    RAM_ECC_Enable();
}

// 4. ECC错误处理
//    - 单bit错误：记录日志，继续运行
//    - 双bit错误：触发安全状态
```

---

## 5. 时钟监控实现

### 5.1 时钟监控配置

```c
/**
 * @brief  时钟监控配置
 * @note   用于检测晶振失效和PLL失效
 * @param  None
 * @retval None
 */
void Clock_Monitor_Config(void) {
    // 1. 使能CSS（Clock Security System）
    // CSS检测HSE（外部晶振）失效
    RCC_ClockSecuritySystemCmd(ENABLE);
    
    // 2. 配置CSS中断
    NVIC_InitTypeDef NVIC_InitStructure;
    NVIC_InitStructure.NVIC_IRQChannel = CSS_IRQn;
    NVIC_InitStructure.NVIC_IRQChannelPreemptionPriority = 0;
    NVIC_InitStructure.NVIC_IRQChannelSubPriority = 0;
    NVIC_InitStructure.NVIC_IRQChannelCmd = ENABLE;
    NVIC_Init(&NVIC_InitStructure);
    
    // 3. 使能CSS中断
    RCC_ITConfig(RCC_IT_CSS, ENABLE);
    
    // 4. 记录配置
    System_Log("Clock monitor enabled: CSS");
}

/**
 * @brief  CSS中断处理
 * @note   当HSE失效时触发
 * @param  None
 * @retval None
 */
void CSS_IRQHandler(void) {
    // 1. 清除中断标志
    RCC_ClearITPendingBit(RCC_IT_CSS);
    
    // 2. 记录故障
    Fault_Log(FAULT_CLOCK_HSE_FAILURE);
    
    // 3. 切换到备用时钟（HSI）
    // STM32会自动切换到HSI
    System_Log("HSE failure, switched to HSI");
    
    // 4. 检查系统是否正常运行
    if(System_GetClockSource() != CLOCK_HSI) {
        // 时钟切换失败
        Fault_Handler(FAULT_CLOCK_SWITCH_FAILED);
    }
    
    // 5. 继续运行（使用HSI）
    // 注意：HSI频率精度较低，可能需要调整波特率等参数
}
```

### 5.2 PLL监控

```c
/**
 * @brief  PLL监控
 * @note   定期检查PLL是否锁定
 * @param  None
 * @retval None
 */
void PLL_Monitor_Task(void) {
    // 1. 检查PLL锁定状态
    if(RCC_GetFlagStatus(RCC_FLAG_PLLRDY) == RESET) {
        // PLL未锁定
        Fault_Log(FAULT_PLL_NOT_LOCKED);
        
        // 尝试重新锁定PLL
        if(PLL_Relock() == ERROR) {
            // PLL重新锁定失败
            Fault_Handler(FAULT_PLL_RELOCK_FAILED);
        }
    }
    
    // 2. 检查系统时钟频率
    uint32_t system_clock = System_GetClockFrequency();
    if(system_clock < EXPECTED_CLOCK_FREQ * 0.9) {
        // 时钟频率过低
        Fault_Log(FAULT_CLOCK_FREQUENCY_LOW);
    }
}

/**
 * @brief  重新锁定PLL
 * @param  None
 * @retval ERROR/SUCCESS
 */
ErrorStatus_t PLL_Relock(void) {
    // 1. 关闭PLL
    RCC_PLLCmd(DISABLE);
    
    // 2. 等待PLL关闭
    for(uint32_t i=0; i<1000; i++) {
        if(RCC_GetFlagStatus(RCC_FLAG_PLLRDY) == RESET) {
            break;
        }
    }
    
    // 3. 重新配置PLL
    RCC_PLLConfig(PLL_SOURCE_HSE, PLL_M, PLL_N, PLL_P, PLL_Q);
    
    // 4. 使能PLL
    RCC_PLLCmd(ENABLE);
    
    // 5. 等待PLL锁定
    for(uint32_t i=0; i<10000; i++) {
        if(RCC_GetFlagStatus(RCC_FLAG_PLLRDY) != RESET) {
            return SUCCESS;
        }
    }
    
    // PLL锁定失败
    return ERROR;
}
```

---

## 6. 电源监控实现

### 6.1 电源监控配置

```c
/**
 * @brief  电源监控配置
 * @note   用于检测电压过低/过高
 * @param  None
 * @retval None
 */
void Power_Monitor_Config(void) {
    // 1. 使能PWR时钟
    RCC_APB1PeriphClockCmd(RCC_APB1Periph_PWR, ENABLE);
    
    // 2. 配置电压检测阈值
    // 阈值：2.9V（可调：2.4V-2.9V）
    PWR_PVDLevelConfig(PWR_PVDLevel_2V9);
    
    // 3. 使能PVD（Power Voltage Detector）
    PWR_PVDCmd(ENABLE);
    
    // 4. 配置PVD中断
    NVIC_InitTypeDef NVIC_InitStructure;
    NVIC_InitStructure.NVIC_IRQChannel = PVD_IRQn;
    NVIC_InitStructure.NVIC_IRQChannelPreemptionPriority = 0;
    NVIC_InitStructure.NVIC_IRQChannelSubPriority = 0;
    NVIC_InitStructure.NVIC_IRQChannelCmd = ENABLE;
    NVIC_Init(&NVIC_InitStructure);
    
    // 5. 使能PVD中断
    PWR_PVDITConfig(ENABLE);
    
    // 6. 记录配置
    System_Log("Power monitor enabled: PVD threshold=2.9V");
}

/**
 * @brief  PVD中断处理
 * @param  None
 * @retval None
 */
void PVD_IRQHandler(void) {
    // 1. 读取电压状态
    if(PWR_GetFlagStatus(PWR_FLAG_PVDO) != RESET) {
        // 电压低于阈值
        Fault_Log(FAULT_POWER_VOLTAGE_LOW);
        
        // 触发安全状态
        Fault_Handler(FAULT_POWER_VOLTAGE_LOW);
    }
    
    // 2. 清除中断标志
    PWR_ClearITPendingBit(PWR_IT_PVDO);
}
```

### 6.2 电源监控任务

```c
/**
 * @brief  电源监控任务
 * @note   定期检查电源状态
 * @param  None
 * @retval None
 */
void Power_Monitor_Task(void) {
    // 1. 检查电压是否在正常范围
    float voltage = ADC_GetVoltage(ADC_VREFINT);
    if(voltage < 3.0f || voltage > 3.6f) {
        // 电压异常
        Fault_Log(FAULT_POWER_VOLTAGE_ABNORMAL);
        System_Log("Voltage abnormal: %.2fV", voltage);
    }
    
    // 2. 检查电源稳定性
    static float voltage_history[10];
    static uint8_t index = 0;
    voltage_history[index++] = voltage;
    if(index >= 10) index = 0;
    
    float variance = Calculate_Variance(voltage_history, 10);
    if(variance > 0.1f) {
        // 电压波动过大
        Fault_Log(FAULT_POWER_VOLTAGE_UNSTABLE);
    }
}
```

---

## 7. 程序流监控实现

### 7.1 程序流监控原理

```
程序流监控原理：
┌─────────────────────────────────────────┐
│ 程序执行流程：                           │
│                                         │
│ 任务A → 任务B → 任务C → 任务D → 喂狗   │
│   ↓       ↓       ↓       ↓           │
│ 标记A    标记B    标记C    标记D         │
│                                         │
│ 监控逻辑：                               │
│ - 检查标记是否按顺序更新                 │
│ - 检查标记更新时间是否超时               │
│ - 如果异常，记录故障                     │
└─────────────────────────────────────────┘
```

### 7.2 程序流监控实现

```c
/**
 * @brief  程序流监控
 * @note   用于检测程序执行顺序错误
 */

// 程序流标记
typedef enum {
    PROGRAM_FLOW_INIT = 0,
    PROGRAM_FLOW_TASK_A,
    PROGRAM_FLOW_TASK_B,
    PROGRAM_FLOW_TASK_C,
    PROGRAM_FLOW_TASK_D,
    PROGRAM_FLOW_FEED_WATCHDOG
} Program_Flow_t;

// 全局变量
volatile Program_Flow_t g_program_flow = PROGRAM_FLOW_INIT;
volatile uint32_t g_program_flow_timestamp = 0;

/**
 * @brief  更新程序流标记
 * @param  flow: 程序流标记
 * @retval None
 */
void Program_Flow_Update(Program_Flow_t flow) {
    // 1. 检查标记顺序
    if(flow != g_program_flow + 1) {
        // 程序流错误
        Fault_Log(FAULT_PROGRAM_FLOW_ERROR);
        System_Log("Program flow error: expected %d, got %d", 
                   g_program_flow + 1, flow);
    }
    
    // 2. 更新标记
    g_program_flow = flow;
    g_program_flow_timestamp = System_GetTime();
}

/**
 * @brief  程序流监控任务
 * @param  None
 * @retval None
 */
void Program_Flow_Monitor_Task(void) {
    // 1. 检查标记是否更新
    uint32_t elapsed = System_GetTime() - g_program_flow_timestamp;
    if(elapsed > PROGRAM_FLOW_TIMEOUT_MS) {
        // 程序流超时
        Fault_Log(FAULT_PROGRAM_FLOW_TIMEOUT);
        System_Log("Program flow timeout: %d ms", elapsed);
    }
    
    // 2. 检查标记是否在预期位置
    if(g_program_flow != PROGRAM_FLOW_FEED_WATCHDOG) {
        // 程序流未到达喂狗位置
        Fault_Log(FAULT_PROGRAM_FLOW_INCOMPLETE);
    }
}

// 在主循环中使用
void Diagnostic_MainLoop(void) {
    while(1) {
        // 任务A
        Program_Flow_Update(PROGRAM_FLOW_TASK_A);
        STO_DiagnosticTask();
        
        // 任务B
        Program_Flow_Update(PROGRAM_FLOW_TASK_B);
        MasterMCU_MonitorTask();
        
        // 任务C
        Program_Flow_Update(PROGRAM_FLOW_TASK_C);
        DataProcessingTask();
        
        // 任务D
        Program_Flow_Update(PROGRAM_FLOW_TASK_D);
        CommunicationTask();
        
        // 喂狗
        Program_Flow_Update(PROGRAM_FLOW_FEED_WATCHDOG);
        Watchdog_Feed();
        
        // 延时
        delay_ms(50);
    }
}
```

### 7.3 堆栈监控

```c
/**
 * @brief  堆栈监控
 * @note   用于检测堆栈溢出
 */

// 堆栈边界标记
#define STACK_CANARY_VALUE 0xDEADBEEF

// 堆栈初始化
void Stack_Monitor_Init(void) {
    // 在主函数开始时，在堆栈末尾填充标记
    uint32_t *stack_top = (uint32_t*)__get_MSP();
    uint32_t stack_size = 0x1000;  // 4KB堆栈
    uint32_t *stack_bottom = stack_top - stack_size/4;
    
    // 填充标记
    for(uint32_t i=0; i<64; i++) {
        stack_bottom[i] = STACK_CANARY_VALUE;
    }
}

/**
 * @brief  堆栈监控任务
 * @param  None
 * @retval None
 */
void Stack_Monitor_Task(void) {
    // 检查堆栈边界标记
    uint32_t *stack_top = (uint32_t*)__get_MSP();
    uint32_t stack_size = 0x1000;
    uint32_t *stack_bottom = stack_top - stack_size/4;
    
    for(uint32_t i=0; i<64; i++) {
        if(stack_bottom[i] != STACK_CANARY_VALUE) {
            // 堆栈溢出
            Fault_Log(FAULT_STACK_OVERFLOW);
            System_Log("Stack overflow detected at offset %d", i*4);
            
            // 记录堆栈使用情况
            uint32_t stack_used = (uint32_t)stack_top - (uint32_t)stack_bottom;
            System_Log("Stack used: %d bytes", stack_used);
            
            break;
        }
    }
}

/**
 * @brief  获取堆栈使用量
 * @param  None
 * @retval 堆栈使用量（字节）
 */
uint32_t Stack_GetUsage(void) {
    uint32_t *stack_top = (uint32_t*)__get_MSP();
    uint32_t stack_size = 0x1000;
    uint32_t *stack_bottom = stack_top - stack_size/4;
    
    // 查找第一个未使用的堆栈位置
    for(uint32_t i=0; i<stack_size/4; i++) {
        if(stack_bottom[i] != STACK_CANARY_VALUE) {
            return i * 4;
        }
    }
    
    return stack_size;
}
```

---

## 8. 通信完整性保护

### 8.1 CRC校验

```c
/**
 * @brief  CRC计算
 * @param  data: 数据指针
 * @param  length: 数据长度
 * @retval CRC值
 */
uint32_t CRC_Calculate(uint8_t *data, uint32_t length) {
    // 1. 使能CRC时钟
    RCC_AHB1PeriphClockCmd(RCC_AHB1Periph_CRC, ENABLE);
    
    // 2. 复位CRC计算器
    CRC_ResetDR();
    
    // 3. 计算CRC
    for(uint32_t i=0; i<length; i++) {
        CRC_CalcCRC8(data[i]);
    }
    
    // 4. 返回CRC值
    return CRC_GetCRC();
}

/**
 * @brief  发送数据（带CRC）
 * @param  data: 数据指针
 * @param  length: 数据长度
 * @retval None
 */
void Communication_SendWithCRC(uint8_t *data, uint32_t length) {
    // 1. 计算CRC
    uint32_t crc = CRC_Calculate(data, length);
    
    // 2. 发送数据
    UART_Send(data, length);
    
    // 3. 发送CRC
    UART_Send((uint8_t*)&crc, sizeof(crc));
}

/**
 * @brief  接收数据（验证CRC）
 * @param  data: 数据缓冲区
 * @param  length: 数据长度
 * @retval SUCCESS/ERROR
 */
ErrorStatus_t Communication_ReceiveWithCRC(uint8_t *data, uint32_t length) {
    // 1. 接收数据
    if(UART_Receive(data, length) != SUCCESS) {
        return ERROR;
    }
    
    // 2. 接收CRC
    uint32_t received_crc;
    if(UART_Receive((uint8_t*)&received_crc, sizeof(received_crc)) != SUCCESS) {
        return ERROR;
    }
    
    // 3. 计算CRC
    uint32_t calculated_crc = CRC_Calculate(data, length);
    
    // 4. 验证CRC
    if(calculated_crc != received_crc) {
        // CRC错误
        Fault_Log(FAULT_COMMUNICATION_CRC_ERROR);
        return ERROR;
    }
    
    return SUCCESS;
}
```

### 8.2 通信超时监控

```c
/**
 * @brief  通信超时监控
 * @param  None
 * @retval None
 */
void Communication_Timeout_Monitor(void) {
    // 1. 检查通信超时
    uint32_t comm_timeout = Communication_GetTimeout();
    if(comm_timeout > COMM_TIMEOUT_THRESHOLD_MS) {
        // 通信超时
        Fault_Log(FAULT_COMMUNICATION_TIMEOUT);
        System_Log("Communication timeout: %d ms", comm_timeout);
    }
    
    // 2. 检查通信错误率
    uint32_t error_count = Communication_GetErrorCount();
    uint32_t total_count = Communication_GetTotalCount();
    float error_rate = (float)error_count / total_count;
    
    if(error_rate > 0.01f) {
        // 错误率过高（>1%）
        Fault_Log(FAULT_COMMUNICATION_ERROR_RATE_HIGH);
        System_Log("Communication error rate: %.2f%%", error_rate * 100);
    }
}
```

---

## 9. 安全机制集成

### 9.1 安全机制初始化流程

```c
/**
 * @brief  安全机制初始化
 * @param  None
 * @retval None
 */
void Safety_Mechanisms_Init(void) {
    // 1. 系统初始化
    System_Init();
    
    // 2. 电源监控（最先初始化）
    Power_Monitor_Config();
    
    // 3. 时钟监控
    Clock_Monitor_Config();
    
    // 4. 内存保护
    Flash_ECC_Config();
    RAM_ECC_Config();
    Stack_Monitor_Init();
    
    // 5. 看门狗（最后初始化）
    IWDG_Config();
    WWDG_Config();
    
    // 6. 通信保护
    Communication_CRC_Config();
    
    // 7. 程序流监控
    Program_Flow_Init();
    
    // 8. 记录初始化完成
    System_Log("All safety mechanisms initialized");
}
```

### 9.2 安全机制主循环集成

```c
/**
 * @brief  诊断MCU主循环（集成所有安全机制）
 * @param  None
 * @retval None
 */
void Diagnostic_MainLoop(void) {
    // 初始化
    Safety_Mechanisms_Init();
    STO_Init();
    Communication_Init();
    
    // 主循环
    while(1) {
        // 1. 程序流标记
        Program_Flow_Update(PROGRAM_FLOW_TASK_A);
        
        // 2. STO电路诊断
        STO_DiagnosticTask();
        
        // 3. 程序流标记
        Program_Flow_Update(PROGRAM_FLOW_TASK_B);
        
        // 4. 主控MCU监控
        MasterMCU_MonitorTask();
        
        // 5. 程序流标记
        Program_Flow_Update(PROGRAM_FLOW_TASK_C);
        
        // 6. 数据处理
        DataProcessingTask();
        
        // 7. 程序流标记
        Program_Flow_Update(PROGRAM_FLOW_TASK_D);
        
        // 8. 通信任务
        CommunicationTask();
        
        // 9. 程序流标记
        Program_Flow_Update(PROGRAM_FLOW_TASK_E);
        
        // 10. 安全机制监控任务
        Power_Monitor_Task();
        PLL_Monitor_Task();
        Stack_Monitor_Task();
        Program_Flow_Monitor_Task();
        Communication_Timeout_Monitor();
        
        // 11. 程序流标记
        Program_Flow_Update(PROGRAM_FLOW_FEED_WATCHDOG);
        
        // 12. 喂狗（最后执行）
        IWDG_Feed();
        WWDG_Feed();
        
        // 13. 延时
        delay_ms(50);
    }
}
```

### 9.3 安全机制故障处理

```c
/**
 * @brief  安全机制故障处理
 * @param  fault_type: 故障类型
 * @retval None
 */
void Safety_Mechanism_Fault_Handler(Fault_Type_t fault_type) {
    // 1. 停止喂狗（触发看门狗超时）
    // 注意：不调用Watchdog_Stop()，让看门狗自然超时
    
    // 2. 记录故障
    Fault_Log_t fault;
    fault.fault_type = fault_type;
    fault.timestamp = System_GetTime();
    fault.system_state = System_GetState();
    Fault_Log_Write(&fault);
    
    // 3. 激活安全状态（STO）
    STO_Deactivate();
    
    // 4. 通知主控MCU
    Communication_SendFault(fault_type);
    
    // 5. 进入安全状态
    while(1) {
        LED_Fault_On();
    }
}
```

---

## 10. 验证测试

### 10.1 安全机制验证测试计划

#### 10.1.1 双看门狗测试

| 测试项 | 测试方法 | 通过标准 | 测试结果 |
|--------|---------|---------|---------|
| IWDG超时检测 | 停止喂狗，观察超时 | 300ms内触发STO | □ |
| WWDG超时检测 | 停止喂狗，观察超时 | 100ms内触发STO | □ |
| WWDG窗口期检测 | 在窗口期外喂狗 | 记录故障 | □ |
| 看门狗喂狗 | 正常喂狗 | 看门狗不触发 | □ |
| 看门狗独立性 | 一个看门狗超时 | 触发STO | □ |

#### 10.1.2 ECC测试

| 测试项 | 测试方法 | 通过标准 | 测试结果 |
|--------|---------|---------|---------|
| Flash单bit错误 | 故障注入 | ECC纠正，记录日志 | □ |
| Flash双bit错误 | 故障注入 | ECC检测，触发安全状态 | □ |
| RAM单bit错误 | 故障注入 | ECC纠正，记录日志 | □ |
| RAM双bit错误 | 故障注入 | ECC检测，触发安全状态 | □ |

#### 10.1.3 时钟监控测试

| 测试项 | 测试方法 | 通过标准 | 测试结果 |
|--------|---------|---------|---------|
| HSE失效 | 停止HSE，观察CSS | 切换到HSI，记录故障 | □ |
| PLL失效 | 故障注入PLL | 检测到PLL失效 | □ |
| 时钟频率检测 | 测量系统时钟 | 频率在正常范围 | □ |

#### 10.1.4 电源监控测试

| 测试项 | 测试方法 | 通过标准 | 测试结果 |
|--------|---------|---------|---------|
| 电压过低 | 降低电压到阈值以下 | 触发安全状态 | □ |
| 电压恢复 | 恢复电压到正常范围 | 记录故障 | □ |
| 电压波动 | 快速变化电压 | 检测到电压不稳定 | □ |

#### 10.1.5 程序流监控测试

| 测试项 | 测试方法 | 通过标准 | 测试结果 |
|--------|---------|---------|---------|
| 程序流顺序错误 | 修改程序流 | 检测到错误 | □ |
| 程序流超时 | 停止更新标记 | 检测到超时 | □ |
| 堆栈溢出 | 深度递归调用 | 检测到堆栈溢出 | □ |

### 10.2 集成测试

```c
/**
 * @brief  安全机制集成测试
 * @param  None
 * @retval None
 */
void Safety_Mechanisms_Integration_Test(void) {
    // 1. 初始化测试
    System_Log("Starting safety mechanisms integration test...");
    
    // 2. 测试看门狗
    System_Log("Testing watchdog...");
    Test_Watchdog();
    
    // 3. 测试ECC
    System_Log("Testing ECC...");
    Test_ECC();
    
    // 4. 测试时钟监控
    System_Log("Testing clock monitor...");
    Test_Clock_Monitor();
    
    // 5. 测试电源监控
    System_Log("Testing power monitor...");
    Test_Power_Monitor();
    
    // 6. 测试程序流监控
    System_Log("Testing program flow monitor...");
    Test_Program_Flow_Monitor();
    
    // 7. 测试通信完整性
    System_Log("Testing communication integrity...");
    Test_Communication_Integrity();
    
    // 8. 测试完成
    System_Log("Safety mechanisms integration test completed");
}

/**
 * @brief  看门狗测试
 * @param  None
 * @retval None
 */
void Test_Watchdog(void) {
    // 1. 测试IWDG
    System_Log("Testing IWDG...");
    IWDG_Feed();
    delay_ms(100);
    // 停止喂狗，等待超时
    // 预期：300ms内触发STO
    
    // 2. 测试WWDG
    System_Log("Testing WWDG...");
    WWDG_Feed();
    delay_ms(50);
    // 停止喂狗，等待超时
    // 预期：100ms内触发STO
}

/**
 * @brief  ECC测试
 * @param  None
 * @retval None
 */
void Test_ECC(void) {
    // 1. 测试Flash ECC
    System_Log("Testing Flash ECC...");
    // 故障注入：翻转Flash单bit
    // 预期：ECC纠正，记录日志
    
    // 2. 测试RAM ECC
    System_Log("Testing RAM ECC...");
    // 故障注入：翻转RAM单bit
    // 预期：ECC纠正，记录日志
}
```

### 10.3 长期运行测试

```c
/**
 * @brief  长期运行测试
 * @note   验证安全机制在长期运行中的可靠性
 * @param  duration_hours: 测试持续时间（小时）
 * @retval None
 */
void Long_Running_Test(uint32_t duration_hours) {
    uint32_t start_time = System_GetTime();
    uint32_t fault_count = 0;
    
    System_Log("Starting long running test: %d hours", duration_hours);
    
    while(1) {
        // 1. 执行主循环
        Diagnostic_MainLoop();
        
        // 2. 检查测试时间
        uint32_t elapsed = System_GetTime() - start_time;
        if(elapsed > duration_hours * 3600000) {
            // 测试完成
            System_Log("Long running test completed: %d hours, %d faults", 
                       duration_hours, fault_count);
            break;
        }
        
        // 3. 每小时记录一次统计信息
        static uint32_t last_log_time = 0;
        if(System_GetTime() - last_log_time > 3600000) {
            last_log_time = System_GetTime();
            System_Log("Test progress: %d/%d hours, faults: %d", 
                       elapsed/3600000, duration_hours, fault_count);
        }
    }
}
```

---

## 附录

### 附录A：安全机制配置检查清单

```
□ 双看门狗
  □ IWDG配置正确（超时时间300ms）
  □ WWDG配置正确（超时时间100ms）
  □ 看门狗独立运行
  □ 喂狗策略正确

□ ECC
  □ Flash ECC使能
  □ RAM ECC使能
  □ ECC中断配置正确
  □ ECC错误处理正确

□ 时钟监控
  □ CSS使能
  □ PLL监控任务
  □ 时钟切换逻辑

□ 电源监控
  □ PVD配置正确
  □ 电压阈值正确
  □ PVD中断配置正确

□ 程序流监控
  □ 程序流标记正确
  □ 监控任务定期执行
  □ 超时检测正确

□ 通信完整性
  □ CRC校验使能
  □ 超时监控使能
  □ 错误率统计
```

### 附录B：常见问题

**Q1: 双看门狗的超时时间如何确定？**
A: IWDG超时时间 = 主循环时间 × 3-5倍，WWDG超时时间 = 主循环时间 × 2-3倍。

**Q2: ECC会降低性能吗？**
A: ECC会增加一些内存访问时间，但通常可以忽略（几个时钟周期）。

**Q3: 程序流监控会影响性能吗？**
A: 程序流监控的开销很小（几个指令），通常可以忽略。

**Q4: 安全机制本身会故障吗？**
A: 安全机制本身也可能故障，但：
- 硬件安全机制（如看门狗、ECC）由MCU硬件实现，可靠性高
- 软件安全机制需要定期测试验证
- 需要故障注入测试验证

**Q5: 如何验证安全机制的有效性？**
A: 通过故障注入测试验证：
- CPU死锁 → 看门狗检测
- Flash错误 → ECC检测
- 时钟失效 → 时钟监控检测
- 等等

---

**文档版本**：1.0
**最后更新**：2026-07-23
**编制**：功能安全咨询助手