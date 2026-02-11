# 🛒 EcoShelf AI: Smart Inventory Spoilage Predictor

**EcoShelf AI** is a data-driven dashboard designed to help retailers reduce food waste and optimize inventory. Built with **Python** and **Streamlit**, it analyzes perishable stock to predict spoilage risks before they happen.

## 🚀 Features
- **📊 Real-time Dashboard:** visualizes inventory health using interactive Plotly charts.
- **⚠️ Risk Calculation:** Automatically categorizes products into **High Risk** (likely to spoil) vs. **Low Risk** (likely to sell out).
- **📅 Expiry Timeline:** A Gantt chart view to see exactly when batches will expire.
- **🤖 EcoBot:** A built-in helper to answer basic questions about stock definitions.
- **⬇️ Export Data:** Download the processed inventory data with risk labels as a CSV.

## 🧠 How It Works (The Logic)
The core of EcoShelf AI relies on two calculated metrics:

1.  **Days Left:** `Expiry Date - Current Date`
2.  **Sell-Out Days:** `Current Quantity / Daily Sales Rate`

**Risk Logic:**
- 🔴 **Expired:** If `Days Left` ≤ 0.
- 🟠 **High Risk:** If `Sell-Out Days` > `Days Left` (Meaning the product will spoil before it can be sold).
- 🟢 **Low Risk:** If `Sell-Out Days` ≤ `Days Left` (Meaning the product will likely be sold before it expires).

## 🛠️ Tech Stack
- **Language:** Python 3.10+
- **Frontend:** Streamlit
- **Data Processing:** Pandas
- **Visualization:** Plotly Express
---

## 📦 Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/ecoshelf-ai.git
   cd ecoshelf-ai
## 📂 Project Structure
```text
Eco-Shelf/
├── assets/
│   └── logo2.jpg              # Project Logo
├── ecoshelf_dashboard.py      # Main Application Code
├── perishable_inventory.csv   # Sample Dataset
├── requirements.txt           # List of dependencies
└── README.md                  # Project Documentation


