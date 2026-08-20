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

## 💡 Highlights

- `Content_Category` shows the strongest relationship with `Engagement_Rate`, with Educational and Customer Story content performing substantially above Entertainment.
- Video reach is concentrated in specific content categories, particularly Product Promotion and Entertainment.
- Platform-level engagement differences largely disappear after accounting for content mix.
- YouTube shows a distinct advantage in live-stream reach.
- Sponsorship increases reach more than engagement, with only a small incremental reach difference after controlling for format.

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
