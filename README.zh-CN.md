# 视频链接提取工具

[English](README.md) | [日本語](README.ja.md) | 简体中文

这是一个Python桌面工具，用于从B站、抖音和快手页面提取视频标题及链接，并保存为CSV表格文件。

## 主要功能

- Tkinter桌面界面
- 提取B站作者主页的视频信息
- 完成人工验证后提取抖音作者主页的视频信息
- 手动登录快手创作者中心后提取视频信息
- 使用pandas导出CSV
- 使用Selenium控制浏览器
- 使用Beautiful Soup解析HTML

## 输出文件

| 平台 | 输出文件 |
| --- | --- |
| B站 | `bilibili_videos_info.csv` |
| 抖音 | `douyin_videos_info.csv` |
| 快手 | `kuaishou_videos_info.csv` |

B站和抖音文件包含标题与视频链接；快手文件还包含发布时间。

## 技术栈

- Python 3
- Selenium
- pandas
- Beautiful Soup 4
- Tkinter
- Google Chrome

## 安装

1. 克隆仓库：

   ```bash
   git clone https://github.com/1xiaohuozi/Video-link-getter.git
   cd Video-link-getter
   ```

2. 安装依赖：

   ```bash
   python -m pip install selenium pandas beautifulsoup4
   ```

3. 安装Google Chrome，并确保Selenium可以启动兼容的Chrome WebDriver。

## 使用方法

运行：

```bash
python main.py
```

- **B站：** 输入作者主页链接后点击提取。
- **抖音：** 输入作者主页链接，在Chrome中完成人工验证，然后确认提示框继续。
- **快手：** 在打开的浏览器中登录快手创作者中心，然后确认提示框继续。

CSV文件会保存到当前运行目录。

## 注意事项

- 工具使用的CSS选择器依赖各平台当前页面结构。
- 抖音的类名和页面结构可能频繁变化。如果提取失效，可以用浏览器开发者工具检查作者主页，并更新`main.py`中的选择器。
- 程序使用10至15秒固定等待时间，页面加载较慢时可能需要调整。
- 请只处理你有权访问的数据，并遵守相关平台规则。
- 仓库目前没有独立的许可证文件。
