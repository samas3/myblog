+++
date = '2026-12-27T14:16:19+08:00'
draft = false
title = '点名器复刻'
+++

## 引言
早九二班同学为了解决点名问题，在网上找到了`梦畅语音点名软件`放到大屏上使用。升入高中后，该文件也流传到了高一20班，成为一段众所周知的佳话（？）。

为探究该程序的实现，~~给生物课带来更好的上课效果，~~ 笔者将教室大屏上的 `RollCall.exe` 文件复制，带回家中使用 [REA](https://github.com/morluto/rea) (Reverse Engineer Anything) 工具进行反编译，最终实现了 100% 的外观及功能还原。现将步骤及踩坑记录如下。

## 免责声明
本文仅供学习，研究和教学目的，方法及代码不用于商业用途。由于原作者[网站](https://www.mengchang.com)域名已被其他网站使用，且软件无用户协议，因此无法获得授权。参考代码已[开源](https://github.com/samas3/rollcall_rebuild)，该代码不构成对原软件的替代或再发布。

研究过程中未以绕过软件授权或技术保护措施为目的。本文内容不构成法律意见。读者基于本文内容进行的任何操作，应自行评估并承担相应的法律与技术风险。如果读者将文中技术或代码用于商业目的、对外分发、或绕过任何保护措施，由此产生的后果与作者无关。

文中使用的 AlphaControls 控件为第三方商业控件，任何将相关技术或控件用于商业产品的行为，需自行取得合法授权。由于其[网站](https://www.alphaskins.com)域名也已被其他网站使用，现无法通过官方途径获取。

## 工具
- AI Agent
- [Delphi XE2 Lite](https://www.jb51.net/softs/40661.html)（由程序信息决定）


## 步骤
1. 先让你的 AI Agent 下载并安装 REA。该步骤可参考其仓库的安装方法。
2. 把原 exe 文件交给 Agent 分析逻辑，并让它给出基本信息和“等效代码”。

对于这个文件，其信息如下：

|      |            |
| ---- | --------- |
| 大小 | 943,616 B |
| 解包大小 | 2,599,424 B |
| 架构 | x86 32-bit |
| 时间 | UTC+8 2012-07-15 18:10:20 |
| 压缩 | UPX |
| 版权 | 版权所有 (C) 2008-2012  梦畅软件 |
3. 根据解包后的 TForm1、DFM 资源和 Delphi 方法表判断为 Delphi VCL 应用
4. AI 给出以下文件：`Unit1.pas`, `Unit1.dfm`, `RollCall.dpr`
5. Delphi 环境配置：安装 Delphi XE2，按以下步骤导入 AlphaControls
    1. 找到 Tools → Options → Delphi Options → Library，在 Library Path 中添加源码所在文件夹的路径。
    2. 双击打开 `acntXXX_R.dpk`，执行 Project → Build
    3. 双击打开 `acntXXX.dpk`，执行 Project → Build
    4. 进入 Component → Install Packages，点击 Add 按钮，然后选择编译生成的 .bpl 文件（此处位于 `C:\Users\Public\Documents\RAD Studio\9.0\Bpl`）
6. 双击打开 `RollCall.dpr`，添加 SpeechLib_TLB
    1. 进入 Component → Import Component...
    2. 选择 "Import a Type Library"，然后在列表中找到并选中 "Microsoft Speech Object Library"
    3. 勾选 "Generate Component Wrappers"，完成添加
7. Project → Build，生成的 exe 在项目目录下
8. 打开原来 exe 的压缩包结构，在 `.rsrc` 目录下找到 ico 文件，用 Resource Hacker 等软件添加图标

## 踩坑
- AI 生成的源代码中错误导入了 TsWebLabel（实际在 TsLabel 中，这一步可以把 AlphaControls 源码也给 AI 分析）
- SpeechLib 报 Access Violation：项目 dfm 中未初始化 SpVoice 对象，导致访问空地址