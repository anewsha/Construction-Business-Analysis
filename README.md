# Construction Contracting Business – Leela & Leela Associates
Business Data Management Capstone at IIT-Madras.
----
## 📌 Project Overview
Leela & Leela Associates is a construction consulting firm in Bengaluru that manages multi-year client projects.  
The firm operates on a client-first approach where customers choose their own suppliers. While flexible, this leads to **dispersed procurement data** and challenges in tracking expenses, anomalies, and budgeting.

This project aims to bring data discipline by analyzing project expense data exported from the **Expense Manager app**.

---

## 🔑 Major Phases

### 1. Business Understanding
- Initial discussion with the business owner to understand context, workflows, and use of the Expense Manager app.  
- Identified challenges: lack of official inventory system, inconsistent categorization, reliance on multiple payment methods.

### 2. Data Collection
- Expense records exported in Excel format for each project.
- Fields included: Date, Amount, Project (Account), Category, Subcategory, Payment Method, Payee/Payer, etc.

### 3. Data Pre-Processing
- Combined multiple Excel files into one dataset.
- Steps included:
  - Duplicate removal and filtering for completed projects.
  - Vendor name standardization (e.g., spelling variations).
  - Date formatting corrections (DD/MM/YYYY vs MM/DD/YYYY).
  - Dropped sparse/irrelevant columns (e.g., Receipt Picture, Tax).
  - Focused only on expenses (negative amounts).

### 4. Data Analysis
- **Project-Wise Analysis**: Spending variation across projects.
- **Category & Subcategory Analysis**: Identified key cost drivers (Labour, Materials, Maistri, Engineers).
- **Vendor Analysis**: Compared pricing consistency and flagged overpriced suppliers.
- **Payment Methods**: Found cash to dominate, but electronic transfers associated with larger payments.
- **Timeline Analysis**: Spending concentrated in the mid-phase of projects.

### 5. Results & Insights
- Labour and Material dominate overall costs.
- Outlier-heavy "Uncategorized" entries point to weak data entry practices.
- Projects like *Sudha Devaraj* show high variability; *Anu* shows stable expenses.
- Vendor-level differences suggest opportunities for negotiation and standardization.
- Mid-phase project costs are highest; late phases consume the least.

### 6. Recommendations
- **Short-Term**: Standardize categories, audit high-variance accounts, vendor dashboards, phase-wise budget alerts.  
- **Long-Term**: Segment subcategories for strategic procurement, optimize payment method usage.
