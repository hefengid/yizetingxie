[README.md](https://github.com/user-attachments/files/35879761/README.md)
<img width="1024" height="500" alt="一则听写-封面图-1024x500" src="https://github.com/user-attachments/assets/3aafd7c1-8c7b-4e66-a08d-b9eadc57c592" />
# yizetingxie
这是一个听写工具，可以方便小学生用来做生词表的听写练习
# 一则听写 · Android

> 给小学生用的语文听写练习 App  
> 本地离线 · 无需注册 · 词库保存在手机里

![一则听写图标](docs/app-icon.png)

**当前版本：** 1.4（versionCode 5）  
**包名：** `com.yize.tingxie`  
**系统要求：** Android 7.0 及以上，重点适配 OriginOS 7 / Android 15、16  
**安装包：** [一则听写-OriginOS7.apk](dist/一则听写-OriginOS7.apk)

---

## 简介

一则听写是一个面向小学生的本地听写工具。它把微信 OCR 复制出来的生词表、老师发的词语表，或者自己整理的 Markdown 词库，变成可以逐词朗读、批改和复习的词语卡。

App 不注册账号、不连接业务服务器，也不需要订阅。词库、错词本和听写报告默认只保存在当前手机里。

适合这些场景：

- 家长下班后给孩子听写，不想一道道念；
- 孩子自己用手机听写，但需要限制“最多听几遍”；
- 把课外词语单独放进「补充词库」；
- 把词库导出成 Markdown，发给别的家长或另一台设备导入。

## 功能

### 词库管理

- 12 个年级学期：一年级上 → 六年级下；
- 1 个同级的「补充词库」，专门放课外词语；
- 首页只显示**已经导入过词语**的词库，没导入的空学期不会占位置；
- 导入微信 OCR 文字，自动识别「第1课 / 第一课 / 一、」等课号；
- 连续文字自动分词，也支持固定 Markdown 词库；
- 导入前预览：逐词保留/取消、修改、加词、改课号、删除整课；
- 追加导入或替换整个学期；
- 长按词语：朗读、修改、删除；
- 按学期导出 Markdown 词库，方便分享和备份。

### 听写

- 三种范围：
  - **随机选词**：可输入数量，跨次不重复；剩余不够时会提示是否全部选中；
  - **按课程听写**：多选课文，最多全选；
  - **错词复习**：错词自动进入复习池，连续 3 次正确自动移出。
- 选定范围后选择听写方式：
  - **家长听写**：卡片显示词语和拼音，家长点喇叭听读音，或自己读；点卡片移到「已听写」；
  - **自主听写**：卡片只显示喇叭，不显示词语；每张卡最多听 3 遍，第 3 遍自动移到「已听写」。
- 听写时支持重听、撤回上一个、遮住词面；
- 退出未保存会二次确认。

### 批改与报告

- 单击词卡：正确（绿色）；
- 双击词卡：错误（红色）；
- 没点的默认正确，可以提前「批改结束」；
- 错词自动进入错词本；
- 报告统计已听写、正确、错误、未保存结果；
- 保存最近听写记录。

### 数据与备份

- 词库、错词、报告、设置保存在手机本地 WebView 存储；
- 无账号系统、无广告、无统计分析 SDK；
- 设置里可以导入/导出 JSON 备份；
- 可以清空全部数据；
- 卸载 App 会删除本地数据，卸载前请先导出备份。

## 快速开始

1. 安装 APK（首次安装需要允许“未知来源应用”）。
2. 打开 App，点首页「导入词语」。
3. 选择年级学期，粘贴 OCR 文字或 Markdown 词库。
4. 点「自动识别词语」，核对预览后导入。
5. 回到首页，点学期进入词语库，再点「开始听写」。
6. 选择听写范围和方式，听完后批改。
7. 在「报告」查看结果，在「错词」复习错词。

## 固定 Markdown 词库格式

推荐使用这个格式分享词库：

```markdown
<!-- 一则听写词库 v1 -->
# 一年级上册

## 第1课

- 春暖花开
- 春天
- 花朵

## 第4课

- 觉得
- 睡觉
```

规则：

- 每个 `-` 列表项就是一个完整词语，**不会自动拆分**；
- 「春暖花开」不会被拆成四个词；
- 标题里有没有课号都可以；
- 没有 Markdown 标记时，才回退到 OCR 自动分词。

## 读音策略

手机系统 TTS 不能百分百保证多音字正确。App 采用保守策略：

1. 词语不含多音字：直接调用系统中文 TTS；
2. 含多音字且在人工校对词表里：按校对读音朗读；
3. 含多音字但未校对：**只显示拼音，不自动朗读**，请家长读，避免读错。

可以在设置里试听系统语音、切换语音引擎或调整语速。部分手机需要先在系统设置里安装中文 TTS 引擎。

## 安装与升级

### 全新安装

- 把 `dist/一则听写-OriginOS7.apk` 传到手机；
- 用文件管理器打开安装；
- OriginOS 提示“未经安全检测”时，选择继续安装；
- 如果提示禁止安装未知来源应用，允许当前文件管理器安装。

### 从旧包升级

当前包名是 `com.yize.tingxie`，旧包名是 `com.xiaoci.tingxie`，两者在 Android 里是**两个独立应用**，不会自动覆盖。

迁移步骤：

1. 打开旧版「一则听写」；
2. 设置 → 数据备份 → 导出备份，保存 JSON；
3. 安装新版 APK；
4. 打开新版，设置 → 数据备份 → 导入备份；
5. 确认词库、错词、报告恢复后，再卸载旧版。

旧版卸载会删除旧包数据，但新版已经导入备份，不受影响。

## 开发

### 技术栈

| 层 | 实现 |
|---|---|
| Android 外壳 | Java，原生 `WebView` |
| 页面 | HTML + CSS + 原生 JavaScript（ES Modules） |
| 本地数据 | WebView `localStorage` |
| 朗读 | Android `TextToSpeech` + JS 桥 |
| 文件导入/导出 | Android Storage Access Framework |
| 构建 | `javac` + `aapt2` + `d8` + `zipalign` + `apksigner`，不使用 Gradle |

### 目录

```text
app.js                    路由、状态、导入/听写/批改流程
index.html                页面外壳
styles.css                全局样式
src/
  data.js                 词库、错词、报告、设置
  parser.js               OCR 清洗、课号识别、导入预览
  segmenter.js            本地词频分词
  markdown.js             固定 Markdown 词库解析/导出
  pronunciation.js        拼音与多音字安全策略
  speech.js               浏览器/Android TTS 封装
  session.js              听写会话
  ui.js                   图标、弹层、Toast、长按
  views/                  首页、导入、学期、听写、批改、报告、设置、帮助
android/
  app/src/main/java/com/yize/tingxie/MainActivity.java
  app/src/main/assets/www/ 打包进 APK 的前端资源
  app/src/main/res/        图标、主题、应用名
android-build/            构建脚本、图标脚本、签名配置
dist/                     APK、安装说明、软著材料
tests/core.test.mjs       核心逻辑测试
privacy.html              隐私政策单页
```

### 本地开发

```powershell
python server.py 8787 --no-browser
```

打开 `http://127.0.0.1:8787/`。

运行测试：

```powershell
node tests/core.test.mjs
```

### 构建 APK

需要：

- JDK 17 或 21
- Android SDK Build-Tools 35.0.1
- Android Platform 35（`android.jar`）
- Python 3（构建辅助脚本）

完整命令和签名步骤见 [android/README.md](android/README.md)。

简单流程：

```powershell
node android-build\copy-www.mjs
# 编译 Java、aapt2 资源、d8、合并 classes.dex
# zipalign + apksigner
```

> 如果这个包还没有对外发布，建议改用正式的 release keystore；如果已经对外发布，后续更新必须继续使用同一把 key。不要把签名密码提交到公开仓库。

## 测试

- 核心逻辑测试：`node tests/core.test.mjs`
- 浏览器流程测试：导入 → 预览 → 听写 → 批改 → 报告
- APK 构建检查：包名、版本、`targetSdk`、TTS 查询、图标、v2/v3 签名、`zipalign`

## 已知限制

- 连续文字自动分词不可能 100% 准确，导入预览就是为此设计的；
- 系统 TTS 的读音质量取决于手机语音引擎；
- 词库和报告只存在本机，不提供云同步；
- 卸载或清除应用数据会删除本地内容，请先导出备份；
- 目前只提供 Android 版，没有 iOS 版；
- 当前 APK 使用本地侧载签名，正式上架应用商店前请按商店要求准备发布签名和隐私政策链接。

## 版本记录

| 版本 | 内容 |
|---|---|
| 1.4 | 包名改为 `com.yize.tingxie`；旧版需导出/导入迁移 |
| 1.3 | 改名「一则听写」；新图标加入「听写」二字 |
| 1.2 | 新增「补充词库」 |
| 1.1 | 简化首页、使用帮助、Markdown 导入/导出、家长/自主听写 |
| 1.0 | 首个 Android 版本 |

## 相关文档

- [安装说明](dist/安装说明.txt)
- [隐私政策](privacy.html)
- [Android 工程说明](android/README.md)
- [软著登记填写清单](../一则听写-软著登记填写清单.md)
- [Web / Windows 版说明](README-Web.md)

---

如果这个 App 对你有帮助，欢迎把它推荐给其他家长或老师。
