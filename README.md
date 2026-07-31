# ☕️ Coffee & Wifi 💻

> A web application built with Python and Flask that helps remote workers and digital nomads find the best cafes equipped with reliable Wi-Fi, power sockets, and quality coffee.

---

## 🚀 About the Project

Coffee & Wifi is a lightweight CRUD web application developed as part of Python learning path. It allows users to browse a curated list of cafes with specific ratings for coffee quality, Wi-Fi strength, and power socket availability, as well as submit new cafes to the database.

---

## ✨ Features

* Interactive Cafe Directory: View a clean table containing cafe names, opening/closing times, Google Maps directions links, and visual rating indicators.
* Add New Cafes: Form validation using Flask-WTF to securely add new locations.
* Persistent Storage: Data is stored and managed using a lightweight CSV file (cafe-data.csv).
* Responsive Design: Styled using Bootstrap 5 and custom CSS for a modern dark-mode aesthetic.

---

## 🛠️ Built With

* Python (v3.x)
* Flask (Micro web framework)
* Flask-WTF & WTForms (Form handling and validation)
* Bootstrap 5 & Flask-Bootstrap5 (Frontend layout and styling)
* CSV Module (Data persistence)

---

## 📂 Project Structure

coffee-wifi/
│
├── static/
│   └── css/
│       └── styles.css
│
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── cafes.html
│   └── add.html
│
├── .gitignore
├── cafe-data.csv
├── main.py
└── requirements.txt

---

## ⚙️ Como Executar o Projeto Localmente

1. Clone este repositório:
   git clone [https://github.com/SEU-USUARIO/coffee-wifi.git](https://github.com/SEU-USUARIO/coffee-wifi.git)
   cd coffee-wifi

2. Crie e ative um ambiente virtual (Recomendado):
   python -m venv venv
   # No Windows:
   venv\Scripts\activate
   # No macOS/Linux:
   source venv/bin/activate

3. Instale as dependências:
   pip install -r requirements.txt

4. Execute a aplicação:
   python main.py

5. Acesse no seu navegador:
   Abra [http://127.0.0.1:5000](http://127.0.0.1:5000)

---

## 👤 Author

Developed by Luis.