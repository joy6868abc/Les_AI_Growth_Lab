# Auto RSS → AI Summary → Notion → Telegram Workflow  
Automated Information Collection System

This repository contains a modular Python workflow that automatically:

1. Fetches news from an RSS feed  
2. Generates AI summaries using Gemini  
3. Stores structured data into a Notion database  
4. Sends push notifications to Telegram  

This system helps you build a fully automated information pipeline that reduces manual reading time, keeps your knowledge organized, and delivers updates directly to your phone.

## 📁 Project Structure
auto-rss-notion-telegram-workflow/
│
├── README.md
├── .gitignore
├── prompts/
│   ├── prompt_1.txt
│   ├── prompt_2.txt
│   ├── prompt_3.txt
│   ├── prompt_4.txt
│   └── prompt_5.txt

## Features
- RSS fetching
- Gemini summaries
- Notion integration
- Telegram notifications

## Installation
python -m venv rss_env
rss_env\Scripts\activate
pip install -r requirements.txt

## Running Demos
python demo_fetch.py
python demo_ai_summary.py
python demo_notion.py
python demo_telegram.py
python demo_main.py

## License
MIT License
