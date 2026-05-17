# Executive Summary: Strategic Operational and Financial Insights

This report will help  management in strategic planning, resource allocation, and bed capacity optimization, it synthesizes key operational and financial performance metrics across the facility.

The data shows that patient volume is incredibly steady and balanced across the board. This predictability is a huge plus, but because the numbers are so uniform, even small operational slips can impact our bottom line. 

---

## 1. Patient Behavior 

### Insight
When we look at how patients use the Emergency Department, the split between men and women is almost a perfect $50/50$. Out of over 18,102 emergency cases, men accounted for 9,064 (50.07%) and women made up 9,038 (49.93%). While women visit the hospital slightly more often when looking at total admissions, the difference is so small it is practically negligible.

### Management Implication
 Because the patient flow is completely identical across demographics, our staffing and resource models dont need to favor one gender over the other. Instead of tweaking infrastructure for a specific group, management should focus entirely on general throughput efficiency making sure we are moving patients through the system as quickly and smoothly as possible.
## 2. Revenue Pattern 

### Insight
- Total Gross Revenue: **₦1,404,174,862.05 (₦1.40 Billion)**  
- **Diabetes** is the leading revenue-generating condition  

### Management Implication
- Optimize or build more spaces to accomodate patient with diabetes:


---

## 3. Common Medical Condition

### Insight
- **Arthritis** is the most prevalent condition (**9,218 cases**)  
- Drives highest abnormal lab results (**3,156 cases**)  

### Management Implication
- Management should prepare for expansion  
- Prepare for **high diagnostic demand**

---

## 4. Admission Trends 

### Insight
**Admission Distribution:**
- Elective: **33.61% (18,473 cases)**  
- Urgent: **33.46%**  
- Emergency: **32.93%**  

**Seasonality:**
- Peak: **August (4,785 admissions)**  
- Bottom: **February (4,210 admissions)**  

**Medical condition with highest Bed Utilization :**
- **Asthma**  Longest average stay (**15.68 days**)  

### Management Implication
- Use **February** for:
  - Maintenance  
  - Staff leave  

- Prepare for **August peak**:
  - Full-capacity staffing  
  - Ensuring there are adequate hospital amenities  


---

## 5. Medication Usage: 

### Insight
- Most prescribed: **Lipitor (11,140 prescriptions | 20.07%)**  
- Highest revenue: **Ibuprofen (~₦283.8 Million)**  

### Management Implication
- **Lipitor** → Bulk procurement strategy  
- **Ibuprofen** → Bulk procuremnent to generate revenue 

---

## 6. Insurance Contribution: Diversified Payer Mix

### Insight
Top contributors:
- **Cigna**: ₦284,358,819.34 (**20.25%**)  
- Medicare: **20.15%**  
- Blue Cross: **19.97%**  

Variance across payers: **<1%**

### Management Implication
- Maintain **balanced payer relationships**  
- Standardize the operation of HMO provider 

---

## Summary of the Analysis and Report

| Strategic Question        | Analytical Answer         | Data Reference                     | Management Focus                          |
|--------------------------|--------------------------|----------------------------------|-------------------------------------------|
| Who visits most?         | Females (slight lead)    | ~50/50 split                    | Balanced capacity planning                |
| Top revenue driver?      | Diabetes                 | Leading billing contributor     | Consider expansion     |
| Most common admission?   | Elective                 | 33.61%                          | Streamline pre-admissions                 |
| Longest hospital stay?   | Asthma                   | 15.68 days                      | Improve discharge planning                |
| Top payer?               | Cigna                    | ₦284.35M (20.25%)               | Maintain payer balance                    |

---

## Conclusion

The facility operates within a **highly balanced system** characterized by:
- Stable demand distribution  
- Diversified revenue streams    
## To sustain performance, management must:
- Execute **precise capacity planning**   

---## How I cleaned my Data  
To ensure absolute accuracy before running Pivot Tables, charts, and drawing business insights, the dataset underwent rigorous data cleaning steps:
1. **Duplicate Removal:** Identified and eliminated **534 duplicate records** to prevent double-counting patient cases.
2. **Missing Values Handling:** Handled missing fields across clinical categories to protect aggregate baseline values.
3. **Standardization:** Normalized text strings across columns using the Trim and Clean function (`Admission Type`, `Medication`, `Test Results`) for consistent grouping.
4. **Changing the Date format and Removal of Negative sign:** Negative sign were identified and converted in to Absolute Value and formatted the `Billing Amount` column into standard currency values with 2 decimal places.