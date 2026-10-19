# 📱 Social Media Marketing Performance Analysis
This project analyzes social media content performance for a global IT company running campaigns across multiple platforms, including Facebook, Instagram, LinkedIn, TikTok, X.com, and YouTube.

## 🎯 Project Objectives

The analysis examines how **content category, platform, post format, publishing behavior, sponsorship, and geography** relate to engagement, reach, and click performance.

The project focuses on **data discovery, quality assessment, exploratory analysis, and analytical interpretation**, with the goal of identifying meaningful performance patterns and translating them into practical content and platform recommendations.

---

## 📂 Dataset Overview

The dataset contains **5,600 rows and 24 columns** covering six social media platforms:

- Facebook
- Instagram
- LinkedIn
- TikTok
- X.com
- YouTube

The dataset includes information across several dimensions:

| Dimension | Examples |
|---|---|
| Post & Content | `Post_ID`, `Content_Type`, `Content_Category`, `Post_Type`, `Main_Hashtag` |
| Platform & Geography | `Platform`, `Region`, `Country`, `Latitude`, `Longitude` |
| Publishing | `Post_Date`, `Post_Hour`, `Post_Published_At` |
| Performance | `Views`, `Impressions`, `Likes`, `Shares`, `Comments`, `Engagement` |
| Click Metrics | `Clicks`, `Click_Through_Rate` |
| Video / Live Metrics | `Video_Views`, `Live_Stream_Views` |
| Engagement | `Engagement_Rate`, `Engagement_Level` |

---

## 🔎 Analytical Approach

The analysis follows an end-to-end analytical workflow:

**Raw Data → Data Profiling → Data Quality Investigation → Data Cleaning & Validation → Exploratory Analysis → Findings → Recommendations**

## ✨ Highlights

- **Content category is the clearest differentiator in engagement.** Educational and Customer Story posts achieve an average `Engagement_Rate` of **19.9%**, compared with **7.5%** for Entertainment — approximately **2.6× higher**.

- **Reach and engagement do not necessarily move together.** Product Promotion records the highest median post-level reach at **1.45M views**, despite having the second-lowest average engagement rate (**11.6%**).

- **Video reach varies substantially by content category.** **86%** of Product Promotion video posts fall into the high-reach group, compared with **57%** of Entertainment videos and **27–31%** of videos in other categories.

- **Platform differences largely disappear after accounting for content mix.** The raw engagement-rate spread across six platforms narrows from **1.52 percentage points** to **0.37–1.29 percentage points** within individual content categories, with no consistent platform leader.

- **YouTube stands out for live-stream reach.** Its median `Live_Stream_Views` reaches **1.25M**, approximately **4.4–7.2×** the medians observed on the other platforms carrying live streams.

- **Sponsorship is associated with higher reach, not higher engagement.** Sponsored posts have **39% higher median reach** overall, but the difference falls to approximately **8% among video posts**; engagement rate and CTR remain broadly similar to organic content.

## 🛠️ Tools & Technologies

- **Python**
  - pandas
  - NumPy
  - Matplotlib
- **Jupyter Notebook**
- **Microsoft Excel** — source dataset
  
---

## ⚠️ Limitations

The dataset contains several structural characteristics that constrain interpretation, including cross-posted records, replicated platform metrics, incomplete click coverage, and limited comparability of `Video_Views` across platforms.

The analysis is observational and covers January 2024 to May 2025, with May 2025 only partially represented. Detailed analytical limitations are documented in the notebook.

---

## 📁 Project Structure

```text
social-media-marketing-performance-analysis/
│
├── data/
│   └── data-raw.xlsx
│
├── social_media_marketing_analysis.ipynb
│     └── Full analysis
│         ├── Profiling
│         ├── Data Quality
│         ├── Cleaning & Validation
│         ├── Analysis
│         ├── Key Findings
│         ├── Recommendations
│         └── Limitations
├── social_media_marketing_analysis.html
│
└── README.md
