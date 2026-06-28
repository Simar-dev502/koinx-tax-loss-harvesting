# koinx-tax-loss-harvesting


A responsive **Tax Loss Harvesting Dashboard** built using **React.js** and **Tailwind CSS** as part of the **KoinX Frontend Internship Assignment**. The application allows users to visualize capital gains, select holdings for tax loss harvesting, and view updated capital gains calculations in real time.

---

## 📌 Live Demo

🔗 **Live URL:** https://smart-gain-pal.lovable.app

---

## 📂 GitHub Repository

🔗 https://github.com/Simar-dev502/koinx-tax-loss-harvesting

---

## ✨ Features

- 📊 Displays Pre-Harvesting Capital Gains
- 💹 Calculates After-Harvesting Capital Gains
- ☑️ Select/Deselect Individual Holdings
- ☑️ Select All Holdings
- 🔄 Real-time Tax Loss Harvesting Calculations
- 💰 Displays Estimated Tax Savings
- 📱 Fully Responsive Design
- ⚡ Mock API Integration using Promises
- 🎨 Modern UI inspired by the provided Figma Design
- 📦 Clean Component-Based Architecture
- 🔁 Reusable Components
- ⏳ Loading & Error States

---

## 🖥️ Tech Stack

- React.js (Vite)
- JavaScript (ES6+)
- Tailwind CSS
- React Hooks
- Context API
- Lucide React Icons
- Mock APIs
- Git & GitHub

---

## 📁 Project Structure

```text
koinx-tax-loss-harvesting
│
├── public
│
├── src
│   ├── api
│   │   └── mockApi.js
│   │
│   ├── assets
│   │
│   ├── components
│   │   ├── GainCard.jsx
│   │   ├── HoldingsTable.jsx
│   │   ├── HoldingRow.jsx
│   │   ├── Loader.jsx
│   │   └── Navbar.jsx
│   │
│   ├── context
│   │   └── HarvestContext.jsx
│   │
│   ├── hooks
│   │   └── useHarvesting.js
│   │
│   ├── pages
│   │   └── Dashboard.jsx
│   │
│   ├── utils
│   │   ├── calculateHarvesting.js
│   │   ├── formatCurrency.js
│   │   └── helper.js
│   │
│   ├── data
│   │   ├── holdings.js
│   │   └── capitalGain.js
│   │
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
│
├── package.json
└── README.md
```

---

## ⚙️ Installation

### Clone the repository

```bash
git clone https://github.com/Simar-dev502/koinx-tax-loss-harvesting.git
```

### Navigate to project

```bash
cd koinx-tax-loss-harvesting
```

### Install dependencies

```bash
npm install
```

### Start development server

```bash
npm run dev
```

The application will be available at:

```
http://localhost:5173
```

---

## 📊 Business Logic

The dashboard calculates:

### Pre-Harvesting

- Short-Term Profits
- Short-Term Losses
- Long-Term Profits
- Long-Term Losses
- Net Capital Gains
- Realised Capital Gains

### After-Harvesting

Whenever a holding is selected:

- Positive gains are added to Profits.
- Negative gains are added to Losses.
- Net Capital Gains are recalculated.
- Realised Capital Gains are updated.
- Estimated Tax Savings are displayed if applicable.

---

## 🔄 Mock APIs

The application uses two mocked APIs:

### Holdings API

Returns all user holdings.

### Capital Gains API

Returns capital gains summary.

Both APIs are simulated using JavaScript Promises.

---

## 📸 Screenshots

### Dashboard

> Add dashboard screenshot here

### Holdings Table

> Add holdings table screenshot here

### Responsive Mobile View

> Add mobile screenshot here

---

## 📱 Responsive Design

The application is optimized for:

- Desktop
- Laptop
- Tablet
- Mobile

---

## 🚀 Future Improvements

- Search Holdings
- Sorting & Filtering
- Dark Mode
- Pagination
- Real Backend Integration
- Authentication
- Charts & Analytics
- Export Reports

---

## 📝 Assumptions

- APIs are mocked using JavaScript Promises.
- Holdings data remains static during runtime.
- All calculations are performed on the client side.
- Currency values are displayed in INR (₹).

---

## 👩‍💻 Author

**Simarjeet Kaur**

📧 kaursimerjeet07@gmail.com

🔗 LinkedIn  
https://www.linkedin.com/in/simarjeet-kaur-734b3729b

💻 GitHub  
https://github.com/Simar-dev502

🌐 Portfolio  


---

## ⭐ If you found this project useful, consider giving it a Star on GitHub!
