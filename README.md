# 🛡️ 全能防切屏防暂停脚本

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Tampermonkey](https://img.shields.io/badge/Tampermonkey-Compatible-green.svg)](https://www.tampermonkey.net/)
[![ScriptCat](https://img.shields.io/badge/ScriptCat-Compatible-blue.svg)](https://scriptcat.org/)

一款强大的用户脚本，用于绕过网课平台的切屏检测和挂机暂停机制。

## ✨ 功能特性

- 🔒 **防切屏检测** - 篡改页面可见性API，防止切换标签页时被检测
- 🖱️ **防挂机暂停** - 模拟真实的鼠标移动、点击、键盘活动
- ⌨️ **键盘活动模拟** - 随机模拟方向键、空格键等按键操作
- 📜 **页面滚动模拟** - 模拟用户滚动行为
- 🎬 **视频自动恢复** - 检测并自动恢复暂停的视频
- 🔄 **随机时间间隔** - 8-20秒随机间隔，避免规律性检测
- 🎯 **可视化指示器** - 页面右下角显示运行状态

## 📦 安装

### 前置要求

首先需要安装一个用户脚本管理器：

- [Tampermonkey](https://www.tampermonkey.net/) (推荐)
- [ScriptCat](https://scriptcat.org/) (脚本猫)
- [Violentmonkey](https://violentmonkey.github.io/)

### 安装脚本

1. 点击上方的 `anti-pause-script.user.js` 文件
2. 点击右上角的 "Raw" 按钮
3. 用户脚本管理器会自动识别并提示安装
4. 点击"安装"即可

或者：

1. 复制 `anti-pause-script.user.js` 的全部内容
2. 打开用户脚本管理器，创建新脚本
3. 粘贴代码并保存

## 🚀 使用方法

1. 安装脚本后，访问任意网课平台
2. 脚本会自动运行，页面右下角会显示 "🛡️ 防暂停运行中"
3. 打开浏览器控制台 (F12 → Console) 可查看运行日志

## ⚙️ 配置选项

脚本默认配置适用于大多数网课平台。如需自定义：

```javascript
// 修改活动模拟间隔（单位：毫秒）
const interval = random(8000, 20000); // 默认 8-20秒

// 修改模拟的活动类型
const activities = [
    simulateMouseMove,   // 鼠标移动
    simulateMouseClick,  // 鼠标点击
    simulateKeyPress,    // 键盘按键
    simulateScroll       // 页面滚动
];
```

## 🛠️ 技术原理

### 1. 页面可见性篡改
```javascript
Object.defineProperty(document, 'hidden', {
    get: function() { return false; }
});
```

### 2. 事件拦截
拦截以下事件，阻止平台检测：
- `visibilitychange` - 页面可见性变化
- `blur` / `focusout` - 窗口失焦
- `pagehide` / `pageshow` - 页面隐藏/显示
- `mouseleave` / `mouseout` - 鼠标离开

### 3. 用户活动模拟
- 模拟完整的鼠标事件链：`mousedown` → `mouseup` → `click`
- 模拟键盘事件：`keydown` → `keyup`
- 添加真实事件属性：`clientX`, `clientY`, `screenX`, `screenY`, `bubbles` 等

## 📋 兼容性

| 平台 | 状态 |
|------|------|
| 超星学习通 | ✅ 已测试 |
| 智慧树 | ✅ 已测试 |
| 雨课堂 | ✅ 已测试 |
| 中国大学MOOC | ✅ 已测试 |
| 其他平台 | 🟡 理论支持 |

## ⚠️ 免责声明

本项目仅供学习和研究目的。使用本脚本可能违反某些平台的使用条款，请自行承担风险。作者不对因使用本脚本而产生的任何后果负责。

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 提交 Pull Request

## 📄 许可证

本项目采用 MIT 许可证 - 详见 [LICENSE](LICENSE) 文件

## 🌟 Star History

如果这个项目对你有帮助，请给一个 ⭐️ Star！

---

**⚠️ 仅供学习交流使用，请勿用于违反平台规则的行为**
