# Video Link Getter

English | [日本語](README.ja.md) | [简体中文](README.zh-CN.md)

A small Python desktop tool that collects video titles and links from Bilibili, Douyin, and Kuaishou pages, then exports the results to CSV files.

## Features

- Tkinter desktop interface
- Bilibili author-page extraction
- Douyin author-page extraction with a manual verification step
- Kuaishou Creator Center extraction after manual login
- CSV export through pandas
- Browser automation with Selenium
- HTML parsing with Beautiful Soup

## Output Files

| Platform | Output |
| --- | --- |
| Bilibili | `bilibili_videos_info.csv` |
| Douyin | `douyin_videos_info.csv` |
| Kuaishou | `kuaishou_videos_info.csv` |

The Bilibili and Douyin exports contain titles and video links. The Kuaishou export also contains publishing times.

## Tech Stack

- Python 3
- Selenium
- pandas
- Beautiful Soup 4
- Tkinter
- Google Chrome

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/1xiaohuozi/Video-link-getter.git
   cd Video-link-getter
   ```

2. Install the Python dependencies:

   ```bash
   python -m pip install selenium pandas beautifulsoup4
   ```

3. Install Google Chrome and make sure Selenium can start a compatible Chrome WebDriver.

## Usage

Run the application:

```bash
python main.py
```

Then use the corresponding button:

- **Bilibili:** paste an author-profile URL before starting extraction.
- **Douyin:** paste an author-profile URL, complete any verification in Chrome, and confirm the dialog to continue.
- **Kuaishou:** open the extraction flow, log in to Kuaishou Creator Center in the browser, and confirm the dialog to continue.

CSV files are written to the current working directory.

## Important Notes

- The tool uses CSS selectors that depend on each platform’s current page structure.
- Douyin’s class names and layout change frequently. If extraction stops working, inspect the current author page with browser developer tools and update the selectors in `main.py`.
- The script uses fixed waiting times of 10–15 seconds; slow page loads may require adjustments.
- Use the tool only for pages and data you are authorized to access, and follow the relevant platform rules.
- No standalone license file was found in the repository.
