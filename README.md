# NISM XV Research Analyst Mock Test Platform

A standalone mock-test web app for NISM-Series-XV: Research Analyst exam practice.

## How to run

### Option 1: Open directly
Open `index.html` in Chrome/Edge.

### Option 2: Run local server
```bash
cd nism_mock_test_platform
python -m http.server 8000
```
Then open: http://localhost:8000

## Features
- Full mock test mode with 120-minute timer
- Chapter-wise practice mode
- Negative marking: -0.25 for wrong answer
- Pass mark: 60%
- Review answers with explanations
- Wrong-question retry
- Local progress saved in browser
- Import questions from:
  - JSON file
  - CSV file
  - External JSON/CSV URL
  - Google Sheets published CSV URL

## External source format
Use `data/sample_questions_template.csv` or `data/questions.json` as the reference format.

### CSV columns
id,chapter,difficulty,caseText,question,optionA,optionB,optionC,optionD,answer,explanation,source

`answer` should be A, B, C, or D.

## Deploy
You can deploy this folder on Vercel/Netlify as a static site.
For a full production platform, add Supabase/Firebase for login, question database, leaderboard, and admin question upload.
