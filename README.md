# Trekking Management Application

A full-stack web app for browsing treks, booking slots, and managing trips. It has separate dashboards for trekkers, trekking staff, and admins.

## Features

- **Trekkers:** Browse and filter treks, check available slots, book or cancel a trek, and export booking history as a CSV.
- **Trekking staff:** View assigned treks and manage participants.
- **Admins:** Manage treks, users, staff, and bookings, and view reports.
- **Booking safeguards:** The backend checks slot availability before confirming a booking and prevents duplicate active bookings for the same trek.
- **Notifications:** Users get in-app updates for events like booking confirmations and cancellations.

## Tech stack

| Part | Technology |
| --- | --- |
| Frontend | Vue 3, Vue Router, Vite, Chart.js |
| Backend | Python, Flask, SQLAlchemy |
| Database | SQLite |
| Caching and task broker | Redis |
| Background jobs | Celery Worker and Celery Beat |

## Run locally

On GitHub, click **Code → Download ZIP**, then extract it. Run each block in a **separate terminal**. Start in the extracted project folder each time. In WSL, your Windows files are under `/mnt/c/`.

### 1. Start Redis — WSL

```bash
cd backend
redis-server
```

### 2. Start the Flask backend

```bash
cd backend
python -m pip install -r requirements.txt
python app.py
```

### 3. Start the Celery worker — new WSL terminal

```bash
cd backend
python3 -m pip install -r requirements.txt
python3 -m celery -A tasks worker --loglevel=info -P solo
```

If you installed the backend dependencies in WSL in step 2, you can skip the `pip install` here.

### 4. Start Celery Beat — new WSL terminal

```bash
cd backend
python3 -m celery -A tasks beat --loglevel=info
```

The **worker** runs background jobs such as CSV exports. **Beat** sends scheduled jobs to the worker.

### 5. Start the Vue frontend

```bash
cd frontend
npm install
npm run dev
```

Open the URL printed by Vite. Register as a trekker to try the booking flow: **Browse Treks → Trek Details → Confirm Booking → My Bookings**.
