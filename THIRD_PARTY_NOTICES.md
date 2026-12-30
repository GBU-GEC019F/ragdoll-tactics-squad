# 第三方许可与素材声明

## 代码与自产素材

- 本仓库中的游戏源码（`src/`、`index.html` 等）、关卡/演示数据（`public/data/`）与说明文档由课程项目组 **G16 closeAI** 成员原创，仅用于课程展示；仓库未附根级 `LICENSE`，未另行授予对外复用许可。
- `public/models/` 下的 4 个 GLB 角色模型为本小组用 Blender 基础几何体自行建模导出（见 `public/models/ASSETS.md`），无外部下载、无第三方素材授权。
- `docs/screenshots/` 中的截图与 `favicon.svg` 均由项目运行时截取或程序生成；音效由 Web Audio 实时合成，不使用外部音频文件。
- 关卡与原型参考了人教A版高中数学教材与高考真题用于设计灵感（见 README 说明），未在仓库中分发教材或真题原文。

## 第三方依赖（通过 npm 安装，未复制修改其源码）

| 依赖 | 版本 | 许可证 | 上游 |
|---|---|---|---|
| `three` | ^0.187.0 | MIT | https://github.com/mrdoob/three.js |
| `@dimforge/rapier3d-compat` | ^0.21.0 | Apache-2.0 | https://github.com/dimforge/rapier |
| `vite` | ^8.3.5 | MIT | https://github.com/vitejs/vite |
| `typescript` | ^7.0.2 | Apache-2.0 | https://github.com/microsoft/TypeScript |
| `@types/three` | ^0.186.0 | MIT | https://github.com/DefinitelyTyped/DefinitelyTyped |

构建产物 `dist/` 中打包了上述依赖的编译/压缩代码，随构建生成，不单独提交到仓库。
