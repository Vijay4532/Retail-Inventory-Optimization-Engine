# 🛒 Retail Inventory Optimization Engine 

## 📊 Project Overview
This project is an end-to-end Data Analytics & Supply Chain solution developed for the **Slooze** dataset. The goal was to transform raw, unstructured sales and purchase data into actionable business intelligence using Python.

## 🛠️ Tech Stack Used
* **Language:** Python 3
* **Libraries:** Pandas (Data Manipulation), NumPy (Mathematical Modeling), Matplotlib (Data Visualization)
* **Environment:** Jupyter Notebook / Google Colab

## 🚀 Key Business Logic & Implementations

### 1. ABC Inventory Classification (Pareto Principle)
* **Action:** Classified thousands of SKUs into A, B, and C categories based on their revenue contribution.
* **Impact:** Identified the top 20% of items that generate 80% of the revenue, allowing the purchasing team to prioritize high-value stock.

### 2. Economic Order Quantity (EOQ) & Reorder Points
* **Action:** Developed a mathematical model to calculate the optimal order quantity (EOQ) and dynamic Reorder Points based on historical daily demand and vendor lead times.
* **Impact:** Prevents stockouts for high-demand items while minimizing warehouse holding costs.

### 3. Evaluating Purchasing Mistakes (Dead Stock Analysis)
* **Action:** Engineered a cross-table analysis between `EndInventory` and historical `SalesQuantity` to catch capital inefficiencies.
* **Insight Detected:** Identified severe capital blockage. For example, **Brand 271 and 156 have ZERO yearly sales but have 279 and 191 bottles respectively sitting in the warehouse.** * **Recommendation:** Halt future orders for these specific brands and liquidate current stock via clearance discounts.

---

## 💻 How to Run This Code Locally
1. Clone this repository to your local machine.
2. Ensure you have Python installed along with `pandas`, `numpy`, and `matplotlib`.
3. **Data Dependency:** Place the original Slooze raw data CSV files (`SalesFINAL.csv`, `PurchasesFINAL.csv`, `EndInvFINAL.csv`, etc.) in the same root directory as the notebook.
4. Run the `.ipynb` notebook sequentially.
