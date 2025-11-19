# 🚀 Messaging System with RabbitMQ, Celery, Nginx, and Python

A simple **asynchronous messaging system** demonstrating task processing using **RabbitMQ** and **Celery**. The system exposes HTTP endpoints via a **Python web application (Flask/FastAPI)** served behind **Nginx**.
Tasks include:

✔ Sending an email using Celery
✔ Logging current time
✔ External testing via **ngrok**

---

## 📌 1. Objective

This project demonstrates real-time asynchronous task handling using:

* **RabbitMQ** → Message broker
* **Celery** → Task queue
* **Flask/FastAPI** → Web API
* **Nginx** → Reverse proxy
* **Gunicorn/Uvicorn** → App server
* **Ngrok** → Public endpoint for testing

---

## 🏛 2. System Architecture

```
User → ngrok → Nginx (port 80) → Gunicorn/Uvicorn → Python App
         ↓
   RabbitMQ ← Celery Workers 
         ↓
     SMTP Server (Email)
```

---

## 🔌 3. Endpoints

| Endpoint                   | Description                                |
| -------------------------- | ------------------------------------------ |
| `/action?sendmail=<email>` | Sends an email asynchronously using Celery |
| `/action?talktome`         | Logs the current timestamp into `app.log`  |

---

## ⚙️ 4. Installation & Setup

```bash
# Clone project
git clone <repository-url>
cd Messaging_system

# Create virtual environment
python3 -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### 🐇 Start RabbitMQ

```bash
sudo service rabbitmq-server start
```

### 🧵 Start Celery Worker

```bash
celery -A app.celery worker --loglevel=info
```

### 🌐 Start web application

```bash
gunicorn -b 127.0.0.1:8000 app.app:app
```

### 🔁 Start Nginx (configured to forward to port 8000)

```bash
sudo service nginx restart
```

### 🌍 Start ngrok

```bash
ngrok http 80
```

Use the generated **https URL** for testing.

---

## 📤 5. SMTP Email Configuration

Update your `.env` file:

```env
SMTP_SERVER=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_app_password  # Use Gmail App Password
```

---

## 🧪 6. Test Examples

### Send Email

```bash
curl "https://<ngrok-id>.ngrok-free.dev/action?sendmail=test@example.com"
```

✔ Expected: *“Email task sent…”* and email received.

### Log Time

```bash
curl "https://<ngrok-id>.ngrok-free.dev/action?talktome"
```

✔ Expected: Timestamp added to `logs/app.log`.

---

## 📹 7. Deliverables Checklist

✔ RabbitMQ running
✔ Celery worker executing task
✔ Flask/Nginx responding
✔ Email received
✔ Time logged in `app.log`
✔ ngrok external endpoint working
✔ Screen recording ≤ 3 minutes

---

## 🛠️ Technologies Used

| Component       | Technology         |
| --------------- | ------------------ |
| Web Framework   | Flask / FastAPI    |
| Task Queue      | Celery             |
| Message Broker  | RabbitMQ           |
| Reverse Proxy   | Nginx              |
| App Server      | Gunicorn / Uvicorn |
| Email           | SMTP               |
| Public Endpoint | Ngrok              |
| Language        | Python 3.9+        |

---

## 🎯 Conclusion

This project illustrates a **production-style workflow** using:

* Asynchronous task handling
* Reverse proxy routing
* Background job execution
* External validation via ngrok

It simulates modern backend architecture with **high scalability and reliability**.

---

## 📦 Author

**Sindhu Punyamurthi**


