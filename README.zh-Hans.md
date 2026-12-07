# Museum Heist · 博物馆潜行游戏

[Español](README.md) · [English](README.en.md) · **简体中文**

一个课程项目中的桌面潜行游戏。躲避摄像头和守卫，收集展品，并在时间或步数耗尽前找到出口。

## 本地运行

安装 Python，并确保支持 C++17 的 `g++` 位于 PATH 中。以下命令在仓库根目录运行。游戏启动时会编译 C++ 引擎并打开桌面窗口。

```sh
python -m pip install -r requirements.txt
python game/ui/main.py
```

## 玩法

| 按键 | 操作 |
| --- | --- |
| `1`、`2`、`3` | 选择难度 |
| `Enter` | 开始 |
| `WASD` 或方向键 | 移动 |
| `H` / `B` | 打开教程／返回 |
| `R` | 重新开始 |
| `M` | 返回菜单 |

撞墙会提高警报等级，进入被监视区域会结束游戏。难度会改变地图尺寸、警报上限、步数和时间限制。

## 架构与文档

Pygame 绘制地图和界面。C++ 引擎计算移动、监视范围、警报和得分。两端使用 JSON 交换状态。Python 算法根据更新后的状态推荐路线与目标展品。

[游戏文档](docs/README_DOCS.md) · [课程海报](docs/Museum_Heist_Academic_Poster.pdf) · [技术报告](docs/Museum_Heist_Technical_Report_11.pdf) · [MIT 许可证](LICENSE)
