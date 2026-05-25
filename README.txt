1. Закинь requirements.txt и Procfile рядом с app.py

2. В терминале:
git init
git add .
git commit -m "First commit"

3. Создай репозиторий на GitHub

4. Потом:
git branch -M main
git remote add origin ССЫЛКА_НА_РЕПОЗИТОРИЙ
git push -u origin main

5. На Render:
Build Command:
pip install -r requirements.txt

Start Command:
gunicorn app:app
