---
name: 不道乐跑
description: Android 与 Windows 共用的浅色任务工作区
colors:
  background: "#f2f2f7"
  surface: "#ffffff"
  text: "#192533"
  secondary-text: "#566373"
  muted-text: "#657180"
  action: "#0669df"
  selected: "#edf4ff"
rounded:
  card: "16px"
  control: "10px"
spacing:
  compact: "8px"
  group: "16px"
  desktop: "24px"
---

## Product

不道乐跑沿用现有账号、学校、跑区、路线、任务、回执和记录流程。主要用户需要在手机与桌面查看当前账号的状态、编辑路线并核对任务结果。设计模式为 Operate。

## Layout

控制台按位置、路线、任务、规则、照片、参数、预览组织。执行中和待确认的任务优先呈现。记录页突出学期成绩、历史记录与回执。设置页将账号和更新信息放在前部。

Android 固定三个底栏入口。Windows 侧栏宽 208px，1024px 起显示右侧路线辅助区，1320px 起控制台主体使用双栏。较窄桌面把辅助地图放到主体下方，手机通过路线编辑页操作地图。

## Typography

沿用系统中文字体栈。页面标题 24–26px，分组标题 16px，正文沿用 15px。账号名称在顶部省略，账号管理中展示完整信息。数据使用表格数字，说明文字保持足够对比度。

## Components

白色卡片用单层描边分组，组间距 14–16px。主要按钮采用蓝底白字，次要按钮使用中性色。Android 操作目标至少 44px。按钮、标签页和弹窗沿用现有功能及业务校验。

地图继续使用高德 JS API。编辑页固定头尾操作，手机地图优先占据约半屏，下方信息可滚动。表单保留标签，错误与相关操作一起展示。

## Motion

沿用轻量视图切换和弹窗动画，遵循系统减少动态效果偏好。启动画面在首屏可绘制后收起。

## Figma

[双端可编辑设计稿](https://www.figma.com/design/VWO70MSaDkaWDSYQmJwtrF)

设计稿包含控制台、记录、设置、路线编辑、登录、账号切换的 Android 与 Windows 画板，以及未登录、加载、断网、执行中和待核对状态。账号、成绩和地图示意均为设计示例，客户端展示实际数据。
