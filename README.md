# Retail Customer Retention Analytics — Power BI

## 📋 Business Question
Retail businesses lose revenue when customers stop returning, but it's often unclear *which* customers are at risk and *why*. This project builds a dashboard that lets a store manager see churn risk, purchase behavior, and loyalty effectiveness in one place — without needing to touch raw data.

## 🛠️ Tools Used
- **Power BI** — dashboard design and interactivity
- **Power Query** — data cleaning and transformation
- **DAX** — calculated measures

## 🔍 Approach
1. Integrated customer demographics, transaction history, loyalty program data, and store-level outcomes into a single data model
2. Used Power Query to clean and reshape the data (handling nulls, standardizing categories, joining tables)
3. Built DAX measures for:
   - Customer churn rate
   - Purchase frequency
   - Customer Lifetime Value (CLV)
   - Loyalty program effectiveness
4. Designed an interactive dashboard with slicers so a non-technical manager can filter by store, demographic, or time period

## 📊 Key Insight
Customers in the Gold and Platinum loyalty tiers showed 30–40% higher Customer Lifetime Value than non-members, while churn was concentrated in the Online channel (~25%) and Neighborhood Market stores — well above the ~10% churn rate at Supercenters. A small but valuable segment of high-CLV, long-inactive customers also stood out as prime targets for win-back campaigns. These patterns point to two clear levers for the business: strengthening the online experience and channel service model, and making loyalty rewards more compelling at the top tiers to lift point redemption and cut Basic-tier churn (currently ~40%).

## 🖼️ Dashboard Preview
<img width="1252" height="635" alt="screenshot" src="https://github.com/user-attachments/assets/bcf38670-1976-4d17-a91c-f6d55244ac3a" />
![Dashboard Preview](screenshot.png)

## 📁 Files in this Repo
- `dashboard.pbix` — the Power BI file
- `data/` — source data (or a note on where it came from, if not shareable)
- `README.md` — this file

## 🚀 How to View
1. Download `dashboard.pbix`
2. Open in Power BI Desktop (free download from Microsoft)
3. Explore the filters on each page

---
*Part of a 4-project data analytics portfolio. [See all projects →](https://github.com/chalsigit2004)*
