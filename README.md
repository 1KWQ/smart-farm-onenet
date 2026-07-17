# smart-farm-onenet
基于 STM32F1+FreeRTOS 开发的智慧农场环境监测物联网终端，搭载 ESP8266 通过 AT-MQTT 对接中国移动 OneNET 云平台；实现传感器数据双向云交互、片内 Flash 断电参数保存、W25Q 外置 Flash 事件日志存储、独立看门狗整机故障监控、系统分级低功耗管理，采用分层 BSP 软件架构，具备工业级设备稳定容错能力
