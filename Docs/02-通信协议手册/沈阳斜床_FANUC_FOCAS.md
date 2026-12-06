# FANUC FOCAS4.09 协议读写方法分析

## 概述

FANUC FOCAS (FANUC Open CNC API Specifications) 是通过以太网与 FANUC CNC 控制器通信的 API 库。核心为 `FWLIB32.dll` 原生 C 库。

- **连接方式**: 以太网 TCP/IP，默认端口 8193
- **句柄类型**: `ushort FlibHndl`
- **返回值**: `short`，0 = 成功 (`EW_OK`)，负数 = 错误

---

## 本项目实际使用的函数

### 读信号 — PMC 接口（#1000~#1199）

本项目的 ST112 斜床交互信号（#1001~#1105）是 PMC 信号，**不能用 `cnc_rdmacro`**，必须用 `pmc_rdpmcrng`：

```csharp
[DllImport("FWLIB32.dll")]
public static extern short pmc_rdpmcrng(
    ushort FlibHndl, short adrType, short dataType,
    short startAdr, short endAdr, short length, [Out] IODBPMC0 a);
```

**地址类型**: 0=G, 1=F, 2=Y, 3=X, 4=A, 5=R, 6=T, 7=K, 8=C, 9=D, 10=E, 11=M

**本项目地址映射**：
- #1000~#1099 → PMC type=1 (F寄存器：CNC→PMC)
- #1100~#1199 → PMC type=0 (G寄存器：PMC→CNC)
- PMC地址 = 编码地址 - 1000（或1100）

### 写信号 — PMC 接口

```csharp
[DllImport("FWLIB32.dll")]
public static extern short pmc_wrpmcrng(
    ushort FlibHndl, short adrType, short dataType,
    short startAdr, short endAdr, short length, [In] IODBPMC0 a);
```

### 写加工参数 — 宏变量（#800~#999）

```csharp
[DllImport("FWLIB32.dll")]
public static extern short cnc_wrmacro(
    ushort FlibHndl, short startNo, short endNo, int data, short length);
```

### 连接管理

```csharp
[DllImport("FWLIB32.dll")]
public static extern short cnc_allclibhndl3(
    string ip, ushort port, int timeout, out ushort FlibHndl);

[DllImport("FWLIB32.dll")]
public static extern short cnc_freelibhndl(ushort FlibHndl);
```

### CNC 状态读取

```csharp
[DllImport("FWLIB32.dll")]
public static extern short cnc_statinfo(ushort FlibHndl, [Out] ODBST a);
// ODBST: short dummy, tmmode, alarm(1=有报警), run(0=停止,1=等待,2=运行中,3=MDI,4=急停), edit
```

---

## 本项目 ST112 斜床信号地址表

| 编码地址 | 信号 | 方向 | PMC类型 | PMC地址 | API |
|:---:|------|:---:|:---:|:---:|------|
| #1000 | 机床就绪 | 读 | F(1) | 0 | pmc_rdpmcrng |
| #1001 | 请求数据 | 读 | F(1) | 1 | pmc_rdpmcrng |
| #1002 | 请求上料 | 读 | F(1) | 2 | pmc_rdpmcrng |
| #1003 | 尾座夹紧到位 | 读 | F(1) | 3 | pmc_rdpmcrng |
| #1004 | 请求下料 | 读 | F(1) | 4 | pmc_rdpmcrng |
| #1005 | 尾座分开到位 | 读 | F(1) | 5 | pmc_rdpmcrng |
| #800 | 版辊长度 | 写 | 宏变量 | — | cnc_wrmacro |
| #801 | 成活直径 | 写 | 宏变量 | — | cnc_wrmacro |
| #802 | 堵孔尺寸 | 写 | 宏变量 | — | cnc_wrmacro |
| #909 | 加工模式 | 写 | 宏变量 | — | cnc_wrmacro |
| #1101 | 数据下发完成 | 写 | G(0) | 1 | pmc_wrpmcrng |
| #1102 | 天车上料到位 | 写 | G(0) | 2 | pmc_wrpmcrng |
| #1103 | 天车上料完成 | 写 | G(0) | 3 | pmc_wrpmcrng |
| #1104 | 天车下料到位 | 写 | G(0) | 4 | pmc_wrpmcrng |
| #1105 | 天车下料完成 | 写 | G(0) | 5 | pmc_wrpmcrng |

---

## 错误码速查

| 错误码 | 名称 | 含义 |
|:---:|------|------|
| 0 | EW_OK | 正常 |
| -1 | EW_BUSY | 忙 |
| -2 | EW_RESET | 复位/停止发生 |
| -7 | EW_VERSION | CNC/PMC版本不匹配 |
| -8 | EW_HANDLE | 句柄错误 |
| -16 | EW_SOCKET | Socket错误 |
| -17 | EW_PROTOCOL | 协议错误 |
| 1 | EW_FUNC | 命令准备错误 |
| 2 | EW_LENGTH | 数据块长度错误 |
| 3 | EW_NUMBER | 数据号/地址范围错误 |
| 4 | EW_ATTRIB | 数据属性错误 |
| 5 | EW_DATA | 数据错误 |
| 7 | EW_PROT | 写保护 |
| 12 | EW_MODE | CNC模式错误 |
| 15 | EW_ALARM | 报警已发生 |
| 16 | EW_STOP | CNC未运行 |
