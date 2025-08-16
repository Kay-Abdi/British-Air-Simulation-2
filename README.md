 ✈️ Predictive Modeling of Customer Bookings


This project explores a **flight bookings dataset** and applies machine learning techniques to predict whether a booking is completed.  
It demonstrates **EDA, feature engineering, and Random Forest modeling** on 50,000+ records.

---
 📊 Features
- Cleaned and prepared raw booking data  
- Encoded categorical variables  
- Removed duplicate records  
- Trained a **Random Forest Regressor**  
- Evaluated model using out-of-bag (OOB) score  

---

 Key Insights
- Top drivers of booking completion:  
  - **Purchase lead** (days booked in advance)  
  - **Route** (origin–destination)  
  - **Length of stay**  
  - **Booking origin country**  
  - **Flight hour**  

Current model OOB score: ~0.057 (baseline for further improvement).

---

## ⚙️ Tech Stack
- Python, Pandas, NumPy  
- Matplotlib, Seaborn  
- scikit-learn  

---

## 🚀 Usage
Clone the repo and run the notebook:
```bash
git clone git@github.com:Kay-Abdi/British-Air-Simulation-2.git
cd British-Air-Simulation-2
jupyter notebook customer_booking.ipynb
