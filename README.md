# 🚘 VehicleUserManagementSuite (C++)

A C++ console application for managing users, vehicles, and manager profiles. Features plain-text data storage, vehicle assignment, and a clean command-line interface (CLI). ✨

## ✨ Features

- 👤 **User Management:** Add and list users (name, national code, password).
- 🚘 **Vehicle Management:** Add and list vehicles (code, brand, model, capacity).
- 🔗 **Vehicle Assignment:** Link vehicles to registered users.
- 👨‍💼 **Manager Profile:** Store manager information.
- 💾 **Data Persistence:** Store information in plain-text files:
  - `users.txt`
  - `vehicles.txt`
  - `manager.txt`
- 📊 **Formatted Tables:** Clean, fixed-width console output using `iomanip`.

## 🛠️ Technologies

- C++
- C++17
- File Handling
- Standard C++ Library

## ▶️ Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/IDA-ce/-vehicle-user-management-suite.git
cd -- -vehicle-user-management-suite
```

### 2. Build the project

```bash
g++ -std=c++17 main.cpp -Imodels -Iutils -o license-center
```

### 3. Run the application

**Windows:**
```bash
.\license-center.exe
```

**Linux:**
```bash
./license-center
```

## 💡 Key Highlights

- Simple command-line interface
- Persistent local data storage
- Structured data management
- User and vehicle relationship management
- Lightweight implementation without requiring a database

## 📌 Project Status

Completed

---

**Developed by IDA-ce**
