# 📱 Expense Tracker (Android)

A smart Android application that automatically tracks expenses by analyzing **SMS messages** and **screenshots** using on-device processing.

---

## 🚀 Features

- 📸 Detect expenses from screenshots using OCR
- 📩 Parse transaction SMS automatically
- 💾 Fully local storage (no cloud dependency)
- 🔒 Privacy-first (all processing on-device)
- 📊 Simple expense tracking dashboard *(planned)*

---

## 🛠️ Tech Stack

- **Language:** Kotlin  
- **UI:** Jetpack Compose  
- **Architecture:** MVVM + Clean Architecture  
- **Database:** Room  
- **Dependency Injection:** Hilt  
- **OCR:** Google ML Kit  
- **Background Processing:** WorkManager  

---

## 🧠 How It Works

### 📸 Screenshot Processing

1. Detect new screenshots from storage  
2. Extract text using OCR (ML Kit)  
3. Parse monetary values using regex  
4. Save detected expense  

### 📩 SMS Processing

1. Listen for incoming SMS  
2. Filter transactional messages  
3. Extract amount and transaction type  
4. Save to database  

---

## 📁 Project Structure

```
Expense_Tracker/
│
├── app/
│ ├── data/ # Data layer (Room DB, repositories)
│ │ ├── local/
│ │ ├── repository/
│ │ └── model/
│ │
│ ├── domain/ # Business logic
│ │ ├── model/
│ │ ├── repository/
│ │ └── usecase/
│ │
│ ├── presentation/ # UI layer
│ │ ├── screens/
│ │ ├── viewmodel/
│ │ └── components/
│ │
│ ├── utils/ # OCR & parsing helpers
│ ├── service/ # SMS listener, background workers
│ └── di/ # Dependency injection (Hilt)
│
├── docs/
├── README.md
└── build.gradle

```

---

## 🔐 Permissions

The app requires the following permissions:

- `READ_SMS` – for detecting transaction messages  
- `READ_MEDIA_IMAGES` / storage access – for screenshot processing  

> ⚠️ Note: These permissions are sensitive. Google Play may restrict usage unless properly justified.

---

## 🧪 Sample Parsing Logic

Example SMS:

"INR 500 debited from your account"

Detected:

- Amount → 500  
- Type → Expense  

---

## 📌 Roadmap

- [ ] Manual expense entry  
- [ ] SMS parsing engine  
- [ ] Screenshot OCR processing  
- [ ] Expense categorization (Food, Travel, etc.)  
- [ ] Monthly analytics dashboard  
- [ ] Export to CSV  
- [ ] Cloud sync (optional)  

---

## ⚠️ Disclaimer

- SMS access and background data processing are subject to Android and Google Play policies  
- This app is intended for **personal use / experimentation** unless compliance requirements are met  

---

## 🤝 Contributing

Contributions, ideas, and improvements are welcome!

---

## 📄 License

This project is licensed under the MIT License.
