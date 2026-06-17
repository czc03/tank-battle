# 🎮 坦克大战 (Tank Battle)

一个纯 HTML/CSS/JavaScript 的双人坦克对战游戏，直接在浏览器中运行。

## 🎯 游戏特色

- **双人对战** — 两位玩家在同一键盘上对战
- **精美画面** — Canvas 绘制的坦克、砖块、钢铁墙壁和粒子特效
- **音效反馈** — 使用 Web Audio API 生成的实时音效
- **可破坏地形** — 砖墙可被子弹摧毁，钢铁墙壁不可摧毁
- **生命值系统** — 每辆坦克有 100 点生命值，3 发子弹即可击毁
- **5 分获胜** — 先获得 5 分的玩家获胜

## 🎮 操作方式

| 操作 | 玩家一 🟢 | 玩家二 🔴 |
|------|----------|----------|
| 上移 | `W` | `↑` |
| 下移 | `S` | `↓` |
| 左移 | `A` | `←` |
| 右移 | `D` | `→` |
| 射击 | `空格` | `Enter` |

## 🚀 快速开始

1. 克隆仓库：
   ```bash
   git clone https://github.com/YOUR_USERNAME/tank-battle.git
   ```
2. 直接用浏览器打开 `index.html` 即可开始游戏
3. 点击「开始游戏」，3 秒倒计时后开始对战！

## 🛠️ 技术栈

- HTML5 Canvas
- CSS3 动画
- 原生 JavaScript（无框架）
- Web Audio API

## 📁 项目结构

```
tank-battle/
├── index.html    # 游戏主文件（包含 HTML/CSS/JS）
└── README.md     # 项目说明
```

## 🎮 游戏截图

![游戏截图](screenshot.png)

---

Made with ❤️ | 纯前端实现，无需服务器
