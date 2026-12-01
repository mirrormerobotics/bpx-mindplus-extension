# BPX 接入 Mind+

[English](README.md) | 中文

BPX 机器人扩展可通过 Mind+ V2 的 Python 积木连接并控制 BPX、读取状态。参见[积木概览](extension/README.zh-CN.md#五确认-bpx-积木已经出现)和[示例程序](extension/README.zh-CN.md#八常用积木及用法)。

扩展内置 Windows 64 位版 [BPX SDK 1.0.9](https://github.com/mirrormerobotics/bpx_sdk_open)，支持 CPython 3.8–3.14。SDK 根据当前 Python 版本自动选择原生模块，不支持 32 位 Python 或 PyPy。

## 积木

积木位于「BPX机器人」分类下：

- 连接：连接 BPX（机器人 IP）、是否已连接、断开连接
- 姿态与动作：站立、趴下、急停、关节重置（需贴地姿态）、左侧翻 / 右侧翻、向上 / 前 / 后 / 左 / 右跳
- 步态：行走、奔跑、遛步、跳跃、正立、倒立、直腿跳
- 运动：按速度前进、横移、转向；按速度运动指定秒数后停止；停止移动
- 状态读取：电量（%）、IMU 横滚角 / 俯仰角 / 偏航角、当前运动状态、当前步态、当前子步态

## 示例程序

连接机器人、加载扩展的完整步骤见：[中文教程](extension/README.zh-CN.md) | [English Guide](extension/README.en.md)

下面的示例均使用 0.1.3 扩展。每张图是一个独立程序。图中的 IP 请替换成实际地址。


### 1. 关节重置

“BPX 关节重置（需贴地姿态）”用于向机器人发送一次位置标零请求，随后等待 1 秒。它不是让机器人站立，也不是普通的停止指令。

- 正常使用时，如果机器人已经完成正确初始化，不必重置。
- 仅在机器人使用说明或技术支持明确要求重新标零时使用。
- **执行前必须确认机器人足底、小腿以及小腿和大腿连接处均接触地面。**

标零姿态要求见 [官方 SDK 运控调用层说明](https://github.com/mirrormerobotics/bpx_sdk_open/blob/master/README.zh-CN.md#运控调用层)。

### 2. 按指定速度运动一段时间，然后停止

以图中的积木为例：

```text
BPX 按速度 前进［0］横移［0］转向［0.2］持续［4］秒后停止
```

含义是：按转向参数 `0.2` 运动约 4 秒，然后自动执行停止流程。

![按指定速度转向 4 秒后停止](extension/assets/bpx-timed-velocity.png)

这个积木可以近似等效为以下结构（循环调用会产生少量额外耗时）：

```text
重复执行［20］次
    BPX 速度 前进［0］横移［0］转向［0.2］
    等待［0.2］秒
BPX 停止移动
```


### 3. 切换步态

“BPX 使用……步态”用于选择步态；
下面以遛步、奔跑为例。

**遛步：**

![切换到遛步并前进](extension/assets/bpx-pace-example.png)


**奔跑：**

![切换到奔跑并前进](extension/assets/bpx-running-example.png)

示例参数不代表适用于所有场地和机器人状态，应先在安全条件下低速测试。

### 4. 侧翻

右侧翻可以按下图搭建：

![右侧翻示例](extension/assets/bpx-right-flip-example.png)

仅在有足够空间和安全保障的条件下操作。

## 支持列表

本仓库当前发布的 BPX Mind+ Python 积木扩展包仅支持：

- Windows 10/11 64 位
- Mind+ V2.0.7 或更高版本
- Mind+ Python 积木模式

暂不支持 Linux 和 macOS。

## 更新日志

- **0.1.4**：随包提供 Windows 版 BPX SDK 1.0.9，并更新中文积木标签。

## 开发指南

- 扩展开发与打包方法见 [中文教程](extension/README.zh-CN.md#扩展开发与打包) | [English Guide](extension/README.en.md#extension-development-and-packaging)
- 更详细的 Mind+ V2 扩展开发说明请参考：[Mind+ 官方扩展开发文档](https://mindplus.dfrobot.com.cn/mp2/Extensions/ExtDevelopmentDocs/extension-development-overview/)
