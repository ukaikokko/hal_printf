# hal_printf
C, C++ の `printf` で実行できることはおおよそできます。

|MCU|動作確認済み?|
|-|-|
|STM32F446RETx|:white_check_mark:|

## 使い方 (Basic)
1. ソースファイルの配置  
`Src/Inc` に `hal_printf.h`  
`Src/Src` に `hal_printf.c`  
を置く

2. 使用したいファイルで `hal_printf.h` を include

3. 初期化処理に以下の処理を記載する  
(UART2 を使用する場合)  
```cpp
HAL_printf_SetInstance(&huart2);
```

4. つかう
```cpp
HAL_printf("Hello, world!\r\n");
HAL_printf("format test: %d\r\n", 7);
```

> [!TIP]
> `HAL_printf()` は `HAL_StatusTypeDef` 型を返します。  
> `HAL_Error` が帰ってきた場合、 `HAL_printf_SetInstance()` が実行されていないか UART 送信の過程でエラーが起きています。 (区別できるようになる機能追加予定)

## 使い方 (Advanced): DMA送信
1. Basicの手順で動作することを確認

2. CubeMX UARTx NVIC Settings `USART2 global interrupt` をオンにする

3. CubeMX UARTx DMA Settingsを以下のようにする

|DMA_Request|Mode|
|-|-|
|USART2_RX|Circular|
|USART2_TX|Circular|

4. CubeMX Project Manager の Advanced Settings にある Register Callbacks の UART, USART を `ENABLE` にする

5. 初期化処理を以下に変更する  
(UART2 を使用する場合)  
```cpp
HAL_printf_SetInstance(&huart2);
HAL_printf_EnableDMA();
```

> [!TIP]
> `HAL_printf_EnableDMA()` は `HAL_StatusTypeDef` 型を返します。  
> `HAL_OK` の場合は初期化に成功しており、 DMA 送信されます。  
> `HAL_OK` 出ない場合は初期化に失敗しており、 `HAL_UART_RegisterCallback()` の結果が返されます。
