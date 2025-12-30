# 📧 Spam Detection Project – Docker Infrastructure + Machine Learning

## 🎯 Project Objective

The goal of this project is to build a **complete email infrastructure** capable of **detecting spam emails** by comparing two approaches:

- 🟢 **Classic SpamAssassin** (rule-based filtering)
- 🔵 **SpamAssassin + Machine Learning** (trained ML model)

The infrastructure is **fully containerized using Docker**, ensuring:

- proper service isolation,
- project reproducibility,
- a realistic architecture close to a professional environment.

---

## 🧱 Global Architecture

The infrastructure is composed of several services connected through an internal Docker network:

- 🌐 **DNS Server**: domain name resolution and MX records  
- 📧 **Mail Server 1**: Postfix + Dovecot + SpamAssassin (no ML)  
- 📧 **Mail Server 2**: Postfix + Dovecot + SpamAssassin + Machine Learning  
- 🧠 **ML Engine**: training, evaluation, and export of the spam detection model  
- 💻 **Webmail Client**: user interface to test email sending and receiving  

---

## 📁 Project Structure

```
projet-spam-detection/
├── docker-compose.yml          # Global service orchestration
│
├── dns/                        # DNS Server (Bind9)
│   ├── Dockerfile
│   ├── named.conf.local
│   ├── named.conf.options
│   └── db.spam.local           # DNS zone file (A, MX, NS)
│
├── mail-server1/               # Mail Server 1 (Classic SpamAssassin)
│   ├── Dockerfile
│   ├── postfix/                # Postfix configuration
│   └── dovecot/                # Dovecot configuration
│
├── mail-server2/               # Mail Server 2 (SpamAssassin + ML)
│   ├── Dockerfile
│   ├── postfix/                # Postfix configuration
│   ├── dovecot/                # Dovecot configuration
│   └── ml/                     # ML scripts and exported model
│       ├── train.py
│       ├── evaluate.py
│       └── spam_model.pkl
│
├── spamassassin/               # Custom SpamAssassin configuration
│   ├── Dockerfile
│   └── local.cf
│
├── webmail/                    # Mail client (Roundcube)
│   └── docker-compose.yml
│
└── README.md                   # Project documentation
```

---

## 🌍 Domain Name Used

A **local domain name** is used to avoid any interaction with the public Internet:

```
spam.local
```

Main records:

- `mail1.spam.local` → Mail Server 1  
- `mail2.spam.local` → Mail Server 2  

---

## 🛠️ Step-by-Step Installation (Beginner-Friendly)

This section explains **step by step**, even for beginners, how to install and run the project.

### Step 1: Install Docker and Docker Compose

```bash
sudo apt update
sudo apt install docker.io docker-compose-plugin
```

Enable Docker at startup:

```bash
sudo systemctl enable docker --now
```

Add your user to the Docker group:

```bash
sudo usermod -aG docker $USER
```

👉 Log out and log back in for changes to apply.

---

### Step 2: Create or retrieve the project

```bash
mkdir projet-spam-detection
cd projet-spam-detection
```

Add all project files and folders.

---

### Step 3: Verify the project structure

```bash
ls
```

Expected directories:

- docker-compose.yml
- dns/
- mail-server1/
- mail-server2/
- spamassassin/
- webmail/

---

### Step 4: Build Docker images

```bash
docker compose build
```

---

### Step 5: Start the infrastructure

```bash
docker compose up -d
```

---

### Step 6: Check running containers

```bash
docker ps
```

---

### Step 7: Test the DNS server

```bash
docker exec -it dns bash
dig mail1.spam.local
dig MX spam.local
```

---

### Step 8: Access the webmail interface

Open your browser:

```
http://localhost:8080
```

---

### Step 9: Stop the project

```bash
docker compose down
```

---

## 🧪 Functional Tests

- Send legitimate emails
- Send spam emails
- Compare detection results between Mail Server 1 and Mail Server 2

---

## 🧠 Machine Learning Component

### Datasets Used

- Enron Corpus
- SpamAssassin Corpus

### ML Workflow

1. Email preprocessing
2. TF-IDF vectorization
3. Model training (Naive Bayes / Logistic Regression)
4. Evaluation (Accuracy, Precision, Recall, F1-score)
5. Model export (`.pkl`)

---

## 🔁 Continuous Learning

Misclassified emails can be:

- automatically stored,
- reinjected into the dataset,
- used for periodic retraining via automated tasks (cron jobs).

---

## 🎓 Academic Objective

This project demonstrates:

- network infrastructure skills,
- email system security,
- real-world Machine Learning integration,
- experimental comparison of spam detection approaches.

---

## 👤 Author

Academic project (Cybersecurity / AI / Networking).

---

## ✅ Conclusion

This project highlights the contribution of Machine Learning to spam detection and shows how a well-designed Docker-based infrastructure can support secure and scalable email systems.
