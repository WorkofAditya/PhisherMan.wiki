# Welcome to PhisherMan Wiki

**PhisherMan** is a powerful, automated phishing toolkit designed for educational and research purposes. It simplifies the process of launching phishing pages and exposing them via stable tunneling services.

> ⚠️ This tool is intended for **ethical use only** — educational, research, and authorized testing. Misuse can lead to legal consequences.

---

## 🚀 Features

* Automated phishing page setup
* Stable tunneling with **Cloudflared** and **localhost.run**
* Lightweight and fast
* No login required for tunnelers
* Actively maintained

---

## ⚙️ System Requirements

* **OS:** Linux (recommended), macOS, android
* **Python:** 3.6 or higher
* **Git:** Required
* **Dependencies:** Listed in `requirements.txt`

---

## 📦 Installation

Open your terminal and run the following commands:

```bash
git clone https://github.com/WorkofAditya/PhisherMan.git
cd PhisherMan
chmod +x Phisherman.py
pip install -r requirements.txt
```

> ✅ You’re now ready to run the tool.

---

## 🛠️ Running PhisherMan

Use the command below to start the tool:

```bash
python3 Phisherman.py
```

Follow the on-screen instructions to:

1. Choose a phishing site template.
2. Select a tunneling method ([Cloudflared](https://github.com/cloudflare/cloudflared) or [localhost.run](https://localhost.run/)).
3. Launch the page and wait for the link to be generated.

---

## 📚 Tunneling Setup

PhisherMan supports two stable tunneling services:

* [Cloudflared](https://github.com/cloudflare/cloudflared)
* [localhost.run](https://localhost.run)

For more info, visit 👉 [Tunneling Setup](https://github.com/WorkofAditya/PhisherMan/wiki/Tunneling-Setup)

---

## 🧑‍💻 Contributing

Want to improve PhisherMan? Contributions are welcome!

---

## 📄 License

This project is licensed under the **Use-Only [License](https://raw.githubusercontent.com/WorkofAditya/PhisherMan/refs/heads/main/LICENSE).**
