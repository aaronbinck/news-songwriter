# Daily News Song (Auto-Generator)

Pipeline:
1) Fetch top headlines (RSS: Reuters/Guardian/WSJ).
2) Pick a wildly different style each day (60 styles in styles.yaml).
3) Generate ORIGINAL lyrics (adult/black humor OK).
4) Normalize acronyms/directions: ICJ→Eye-See-Jay, OH-66→Ohio State Route 66, G7→Jee Seven, COP28→See-Oh-Pee Twenty-Eight, etc.
5) Create a Suno-ready prompt (API or Playwright fallback).
6) Email the result via Gmail API.

First run:
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
playwright install chromium
cp .env.sample .env  # fill it out
python gen_song.py

