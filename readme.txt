# Trekking Management Application (TMA) - MAD 2

Flask API + SQLite + Redis cache + Celery jobs, with a Vue 3 single page UI styled with hand written CSS (no Bootstrap).
## 2. Run it (4 terminals)

```bash
# Terminal 1 - Redis
redis-server

# Terminal 2 - Flask API  (http://localhost:5000)
cd backend
pip install -r requirements.txt
python seed.py          # OPTIONAL demo data (2 staff, 3 users, 5 treks)
python app.py           # creates the SQLite DB + the admin automatically

# Terminal 3 - Celery worker (async CSV export + jobs)
cd backend
celery -A tasks.celery worker --loglevel=info          # Windows: add  -P solo

# Terminal 4 - Celery beat (scheduled jobs: daily reminders, monthly report)
cd backend
celery -A tasks.celery beat --loglevel=info

# Terminal 5 - Vue UI  (http://localhost:5173)
cd frontend
npm install
npm run dev
```

Open http://localhost:5173.
