# 📊 Social Media Influencer Engagement Analysis

## 📌 Project Overview  
This project analyzes TikTok influencer performance using engagement metrics such as average likes, comments, shares, and subscriber counts. The goal is to clean raw influencer data, compute engagement rates, and identify the **top 10 influencers based on engagement rate** rather than follower count alone.

This project demonstrates practical skills in **data cleaning, analysis, and visualization** using Python, Pandas, MS Excel, and Matplotlib.

---

## 🛠 Technologies Used  
- Python  
- Pandas  
- Matplotlib  
- MS Excel  

---

## 📂 Dataset Description  
The dataset contains TikTok influencer information including:

- `tiktok_name`  
- `subscribers`  
- `views_avg`  
- `likes_avg`  
- `comments_avg`  
- `shares_avg`  

### Key data issues handled:
- Numeric values stored as text (e.g., 4.5M, 172K)  
- Missing values  
- Duplicate records  
- Inconsistent formatting  

---

## ⚙️ Data Cleaning & Transformation Steps  

1. Standardized column names  
2. Converted K/M formatted values into numeric format  
3. Handled missing and invalid values  
4. Removed duplicate records  
5. Created new features:
   - `total_engagement = likes + comments + shares`
   - `engagement_rate = total_engagement / subscribers`

A cleaned dataset was saved as:  
**`cleaned_tiktok_influencer_data.csv`**

---

## 📈 Analysis Performed  

- Calculated engagement rate for each influencer  
- Built a pivot table in Excel to summarize engagement rate by influencer  
- Filtered pivot table to show **Top 10 influencers**  
- Created a bar chart visualizing the Top 10 influencers by engagement rate  

---

## 📊 Visualization  

- Bar chart of **Top 10 TikTok Influencers by Engagement Rate**  
- Comparison of influencer engagement efficiency  

---

## 🧠 Key Insights  

- Influencers with smaller subscriber bases often show higher engagement rates.  
- Engagement rate is a more reliable metric than follower count for evaluating influencer impact.  
- The top performers demonstrate strong audience interaction and content effectiveness.

---

## 📦 Project Deliverables  

- ✔ Cleaned dataset with engagement rate  
- ✔ Pivot table showing Top 10 influencers  
- ✔ Bar chart visualization  
- ✔ Insight summary  

---

## ▶️ How to Run the Project  

1. Install required libraries:
   ```bash
   pip install pandas matplotlib

<img width="1189" height="590" alt="image" src="https://github.com/user-attachments/assets/ac2b5fbc-0890-4108-83eb-d220b768a96a" />
