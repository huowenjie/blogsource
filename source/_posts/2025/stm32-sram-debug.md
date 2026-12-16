---
title: MDK 仿真環境下 STM32 RAM 調試方法
date: 2025-07-17 21:03:00
tags: [Stm32, Programming]
categories:
  - 嵌入式開發
---

本文主要記錄 STM32F103C8T6 芯片在 MDK 仿真環境下采用內部 SRAM 啟動程序並調試的方法。

<!-- more -->
## SRAM 調試的特點

1. 速度快，將代碼下載到 SRAM 的速度遠超 FLASH；
2. 理論無限次讀寫，增加芯片的使用壽命，在大量小批量修改代碼並調試的場景，SRAM 調試方式可以顯著增加調試效率，避免頻繁擦寫 FLASH；
3. 掉電會丟失數據；
4. 空間較小。

## 配置 STM32 SRAM 調試的步驟

### BOOT 管腳的配置

STM32 CPU 從地址 0x00000000 獲取堆棧頂的地址，並從啟動存儲器的 0x00000004 指示的地址開始執行代碼。當 BOOT 模式配置為從 FLASH 存儲器啟動時，這兩個地址分別被映射到 0x08000000 和 0x08000004。當 BOOT 模式配置為從內置 SRAM 啟動時，這兩個地址分別被映射到 0x20000000 和 0x20000004。BOOT 模式的配置如下：

| BOOT1引腳 | BOOT0引腳 | 啟動模式    | 映射地址 |
| -------- | --------  | ----------- | ------- |
| 任意值    | 0         | 主閃存存儲器 | 0x08000000 |
| 0        | 1         | 系統存儲器   | 0x1FFFB000（互聯型產品），0x1FFFF000（其他產品） |
| 1        | 1         | 內置SRAM     | 0x20000000 |

基於以上信息，若要使程序從 SRAM 啟動，則需將芯片的 BOOT0 管腳和 BOOT1 管腳均接高電平。

### 在原有工程的基礎上增加一個 DEBUG 配置版本

![](/image/2025/stm32-sram-debug/new-debug01.jpg) ![](/image/2025/stm32-sram-debug/new-debug02.jpg) ![](/image/2025/stm32-sram-debug/new-debug03.jpg)

這樣修改配置後不會影響原有項目的配置。

### 配置中斷向量表

打開工程配置窗口，在C/C++一欄指定默認的宏 VECT_TAB_SRAM 即可。

![](/image/2025/stm32-sram-debug/new-debug04.jpg)

### 配置分散加載文件

這步無需手動配置，打開工程配置界面在 Target 一欄中即可配置，同時還需要在 Linker 一欄中勾選 Use Memory Layout from Target Dialog 項目，用於分配只讀存儲區域和可讀寫數據區域。

![](/image/2025/stm32-sram-debug/new-debug05.jpg) ![](/image/2025/stm32-sram-debug/new-debug11.jpg)

### 配置調試下載初始化文件

打開工程配置窗口，切換到 Debug 一欄，取消勾選 Load Application at Startup 選項同時選擇初始化文件。

![](/image/2025/stm32-sram-debug/new-debug06.jpg)

初始化文件 stm32sram.ini 需要手動創建，該配置文件的內容為：

``` C
/***********************************************************/
/* Debug_RAM.ini: Initialization File for Debugging from Internal RAM */
/******************************************************/
/* This file is part of the uVision/ARM development tools. */
/* Copyright (c) 2005-2014 Keil Software. All rights reserved. */
/* This software may only be used under the terms of a valid, current, */
/* end user licence from KEIL for a compatible version of KEIL software */
/*development tools. Nothing else gives you the right to use this software */
/***************************************************/

FUNC void Setup (void) {
SP = _RDWORD(0x20000000);               // 設置棧指針SP，把0x20000000地址中的內容賦值到SP。
PC = _RDWORD(0x20000004);               // 設置程序指針PC，把0x20000004地址中的內容賦值到PC。
_WDWORD(0xE000ED08, 0x20000000);        // Setup Vector Table Offset Register
}

LOAD %L INCREMENTAL                     // 下載 axf 文件到RAM
Setup();                                //調用上面定義的 setup 函數設置運行環境
```

### 程序調試下載配置

打開工程配置窗口，切換到 Debug 一欄，選擇對應的調試器，然後點擊 Setting 按鈕，在打開的設置界面勾選 Verify Code DownLoad 和 DownLoad to Flash 兩項。

![](/image/2025/stm32-sram-debug/new-debug07.jpg) ![](/image/2025/stm32-sram-debug/new-debug08.jpg)

在上一步打開的工程配置窗口 Debug-Setting 選擇 Flash Download 一欄，在左上方選擇 Do not Erase 選項，同時在右側配置寫入 SRAM 的地址信息，這裡的信息必須和 Target 中配置的信息一致；

![](/image/2025/stm32-sram-debug/new-debug09.jpg) ![](/image/2025/stm32-sram-debug/new-debug10.jpg)

配置結束後，直接進行編譯、調試程序即可。
