# 子平天机 · 八字排盘批命

依《三命通会》《千里命稿》推演的八字排盘批命应用。**单文件、零依赖、完全离线**——所有排盘与批断均在本地完成，不上传任何数据。

## 在线使用

GitHub Pages：仓库 Settings → Pages 部署完成后，访问 `https://<你的用户名>.github.io/<仓库名>/`

## 下载安装包

每次推送到 `main` 分支，GitHub Actions 自动构建：

| 产物 | 平台 | 获取方式 |
|---|---|---|
| 网页版 | 任意浏览器 | GitHub Pages 或直接下载 `index.html` |
| APK | Android | Actions → 最新运行 → Artifacts → `ZipingTianji-Android-APK` |
| DMG | macOS (Apple Silicon + Intel) | Actions → 最新运行 → Artifacts → `ZipingTianji-macOS-DMG` |

> 安装包未签名：Android 需允许「安装未知来源应用」；macOS 首次打开需右键 →「打开」，或在系统设置 → 隐私与安全性中放行。

## 功能

- **四柱排盘**：天干地支、藏干十神、纳音、大运起排（寿星万年历内核，精度可靠）
- **五行损益**：按月令司权与藏干轻重加权计分
- **宗师批命**：格局定性、旺衰用神、古籍印证、性格脾气、口才文采、形貌类象、佛道之缘、学业层次、事业财运、老板还是打工、感情六亲、大运流年
- **名人同参**：44 位古今名人命造三级匹配（同年月日 → 同日柱 → 同日主）
- **命盘档案**：本地保存，按自己/家人/亲戚/朋友/同事/陌生人分类管理
- **导出**：一键复制批文、打印 / 另存 PDF

## 本地开发

```bash
# 网页版：直接用浏览器打开 index.html 即可
# 桌面版调试
npm install && npm start
# 手动打 dmg（需 macOS）
npm run dist:mac
```

## 技术说明

- 排盘内核：[lunar-javascript](https://github.com/6tail/lunar-javascript)（MIT），已内联至 `index.html`
- 批断引擎：本地规则模板——扶抑法定旺衰取用神、月令透干定格局、典籍断语库、刑冲合害判断
- 打包：Capacitor（Android）/ Electron（macOS），见 `.github/workflows/build.yml`

## 声明

命理为传统文化之推演体系，所有论断皆为象理参考，非科学定论，不可替代现实决策。名人命造得于典籍与公开资料，真伪难考，聊备一格。

MIT License
