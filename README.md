# 栖云府 · 中式府邸 3D 漫游

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

沿中轴穿过三进院落，再转入池畔园林。栖云府是一座用 Three.js 构建的中式府邸概念模型，可以从屋顶上方观察院落布局，也能走近厅堂、回廊和小桥，比较日景与夜景。

## 本地运行

使用 Node.js 22.13 或更高版本，在仓库根目录运行以下命令。

```sh
npm ci
npm run dev -- --port 3010
```

打开 [localhost:3010](http://localhost:3010/)，等待场景载入。保持终端运行，按 `Ctrl+C` 停止服务。

## 四个视角，走一遍栖云府

| 视角 | 推荐操作 |
| --- | --- |
| 府邸全景 | 打开「缓缓环游」，先看中轴和侧园的相对位置 |
| 院落俯瞰 | 关闭「显示屋顶」，打开「建筑标注」，观察三进院落的层次 |
| 步入庭院 | 恢复屋顶，切到日景，观察正堂木作和檐下光影 |
| 池畔游园 | 切到夜景，沿水面寻找亭台与小桥 |

拖动旋转，滚轮或双指缩放，鼠标右键拖动平移。找不到建筑时可点击「重置视角」回到全景。模型用于展示传统建筑意象，布局和尺度不对应某座真实府邸的测绘数据。

## 开发指南

- [mansion-model.ts](./app/components/mansion-model.ts) 构建建筑与园林几何结构。
- [mansion-scene.ts](./app/components/mansion-scene.ts) 管理相机、光照与场景状态。
- [mansion-experience.tsx](./app/components/mansion-experience.tsx) 提供视角选择和显示开关。[globals.css](./app/globals.css) 定义页面样式。
- [mansion-agent-tools.ts](./app/components/mansion-agent-tools.ts) 在浏览器支持时注册 `configure_mansion_view`。普通游览无需此接口。

例如，下面的参数会让 `configure_mansion_view` 切换到俯视，隐藏屋顶并显示标注。

```json
{
  "view": "top",
  "roofs": false,
  "labels": true,
  "rotate": false,
  "night": false
}
```

## 验证与贡献

```sh
npx tsc --noEmit
npm run build
```

修改模型后请切换四个视角，检查隐藏屋顶后墙体与庭院的关系，以及夜景下标注是否清晰。反馈显示异常时，请附浏览器版本、当前视角、日夜状态和截图。

## 开源协议

本项目代码采用 [MIT 许可证](./LICENSE)。
