# 🤖 AI Call Agent

> An AI-powered voice assistant built with **Python**, **Flask**, and **Twilio** for automating customer interactions, answering queries, and managing course bookings through voice calls.

<p align="center">

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Flask](https://img.shields.io/badge/Flask-Web%20Framework-black?logo=flask)
![Twilio](https://img.shields.io/badge/Twilio-Voice%20API-red?logo=twilio)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Active-success)

</p>

---

## 📖 Overview

**AI Call Agent** is a conversational voice application that automates customer interactions using voice calls. It integrates Twilio Voice APIs with a Flask backend to provide intelligent responses, answer course-related questions, and streamline booking workflows.

This project demonstrates practical backend development, API integration, modular software design, and conversational AI concepts.

---

## ✨ Features

* 📞 AI-powered voice call automation
* 💬 Intelligent question answering
* 🎓 Course information & recommendations
* 📅 Course booking management
* 📚 Knowledge base integration
* 📊 Sales information support
* 🌐 Responsive Flask web interface
* 🔐 Secure configuration using environment variables
* 🧩 Modular and scalable project architecture

---

## 🛠️ Tech Stack

| Category        | Technologies          |
| --------------- | --------------------- |
| Language        | Python                |
| Backend         | Flask                 |
| Voice Platform  | Twilio                |
| Frontend        | HTML, CSS, JavaScript |
| Configuration   | Python Dotenv         |
| Local Tunneling | Ngrok                 |
| Version Control | Git & GitHub          |

---

## 📂 Project Structure

```text
AI-CALL-AGENT/
│
├── app.py
├── call.py
├── booking_system.py
├── course_booking.py
├── knowledge_base.py
├── question_answerer.py
├── sales_intelligence.py
├── requirements.txt
├── student_bookings.json
├── .env.example
├── .gitignore
│
├── static/
│   ├── app.js
│   └── style.css
│
└── templates/
    └── index.html
```

---

## ⚙️ Installation

### Clone the repository

```bash
git clone https://github.com/kavya-gorantla/AI-CALL-AGENT.git
cd AI-CALL-AGENT
```

### Create a virtual environment

```bash
python -m venv venv
```

### Activate the environment

**Windows**

```bash
venv\Scripts\activate
```

**Linux/macOS**

```bash
source venv/bin/activate
```

### Install dependencies

```bash
pip install -r requirements.txt
```

---

## 🔑 Environment Variables

Create a `.env` file in the project root.

```env
TWILIO_ACCOUNT_SID=your_account_sid
TWILIO_AUTH_TOKEN=your_auth_token
TWILIO_PHONE_NUMBER=your_phone_number
GCP_API_KEY=your_api_key
```

> **Important:** Never commit your `.env` file or API credentials to GitHub.

---

## ▶️ Running the Application

Start the Flask application:

```bash
python app.py
```

Expose your local server using Ngrok (required for Twilio webhooks):

```bash
ngrok http 5000
```

---

## 🔄 Application Workflow

```text
User
   │
   ▼
Twilio Voice Call
   │
   ▼
Flask Server
   │
   ├── Knowledge Base
   ├── Question Answering
   ├── Course Booking
   └── Sales Intelligence
   │
   ▼
Voice Response to User
```

---

## 🚀 Future Enhancements

* 🤖 LLM integration (OpenAI/Gemini)
* 🗣️ Speech-to-Text & Text-to-Speech improvements
* 🌍 Multi-language support
* 💾 Database integration
* 📊 Admin dashboard & analytics
* 👤 User authentication
* 📱 Mobile-friendly interface
* 📈 Call history and reporting

---

## 🤝 Contributing

Contributions are welcome!

1. Fork this repository
2. Create a new feature branch
3. Commit your changes
4. Push your branch
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License**.

---

## 👩‍💻 Author

**Kavya Sree Gorantla**

* GitHub: https://github.com/kavya-gorantla
* LinkedIn: https://www.linkedin.com/in/gorantla-kavya-sree

---

<p align="center">
⭐ If you found this project helpful, consider giving it a star!
</p>
