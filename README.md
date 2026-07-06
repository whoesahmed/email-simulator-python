# 📧 Email Simulator

A terminal-based email simulation system built with Python, demonstrating core Object-Oriented Programming concepts — classes, encapsulation, and object relationships.

---

## 💡 What This Project Demonstrates

This is not just an email app — it's a clean demonstration of OOP principles:

| Concept | Where it appears |
|---|---|
| **Classes & Objects** | `Email`, `User`, `Inbox` |
| **Encapsulation** | Each class owns its own data and behavior |
| **Object relationships** | `User` owns an `Inbox`; `Email` links two `User` objects |
| **Instance methods** | `send_email()`, `read_email()`, `delete_email()` |
| **`__str__` magic method** | Custom string representation of `Email` |

---

## ✨ Features

- 📤 Send emails between users
- 📥 View inbox with read/unread status
- 📖 Read individual emails (auto-marks as read)
- 🗑️ Delete emails by index
- 🕐 Timestamps on every email

---

## 🚀 Quick Start

No external libraries needed — runs on pure Python.

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/Email-Simulator.git
cd Email-Simulator

# Run it
python Email_Simulator.py
```

---

## 🖥️ Sample Output

```
Email sent from Ahmed to Hammad!

Hammad's Inbox:

Your Emails:
1. [Unread] From: Ahmed | Subject: Hello | Time: 2025-04-25 10:20

--- Email ---
From: Ahmed
To: Hammad
Subject: Hello
Received: 2025-04-25 10:20
Body: Hi Hammad, just saying hello!
------------

Email deleted.

Ahmed's Inbox:
Your inbox is empty.
```

---

## 🏗️ Project Structure

```
Email-Simulator/
├── Email_Simulator.py   # Main script — all classes and logic
├── README.md            # This file
├── requirements.txt     # No external dependencies
└── LICENSE              # MIT License
```

---

## 🔩 Class Overview

```
User ──────────► Inbox ──────────► Email[]
 │                                    │
 └── send_email()                     └── mark_as_read()
 └── check_inbox()                    └── display_full_email()
 └── read_email(index)
 └── delete_email(index)
```

### `Email`
Stores sender, receiver, subject, body, timestamp, and read status.

### `User`
Represents a person with a name and an inbox. Can send and receive emails.

### `Inbox`
Manages a list of emails — list, read, and delete by index.

---

## 🛠️ Planned Improvements

- [ ] Interactive CLI menu (no need to edit code to use it)
- [ ] Multiple users with login system
- [ ] Save/load emails from a JSON file
- [ ] Search emails by subject or sender
- [ ] Reply and forward functionality

---

## 👤 Author

Built by **Ahmed** as a Python OOP practice project.

---

## 📄 License

Open source under the [MIT License](LICENSE).
