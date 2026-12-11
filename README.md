Customer Segmentation Project
Segment customers based on behavior and demographics using K-Means Clustering in Python (scikit-learn).

📊 Dataset
300 customers from Chennai, Kanchipuram, Coimbatore, Madurai
Features: Age, Gender, City, Annual Income, Spending Score (1-100), Purchase Frequency, Preferred Category
🛠️ Tools Used
Python, Pandas, scikit-learn, Matplotlib
Power BI (optional for dashboard)
⚙️ Method
Data Cleaning
StandardScaler - Feature Scaling
Elbow Method - to choose optimal K
K-Means Clustering - K = 4
Profiling & Targeted Marketing Strategy
🎯 Results - 4 Segments Found
Segment	Count	Avg Age	Avg Income	Avg Spending	Avg Frequency
Premium Loyalists	78	24.4	₹34,448	85.6	11.7
Value Seekers	83	30.5	₹55,083	64.8	7.7
Occasional / Low Engaged	68	44.0	₹78,128	44.6	4.6
Cautious High Earners	71	54.9	₹94,258	23.6	2.7
Key Insight
Income jasthi na spending jasthi nu illa. Highest earners thaan lowest spending. Behavior > Demographics.

Segment Strategy
Premium Loyalists: VIP loyalty, early access, referral rewards
Value Seekers: Combo offers, festival discounts, cashback
Occasional: Re-engagement mail, win-back coupons
Cautious High Earners: Trust building, premium quality, personal assistance
📁 Files
Customer_Segmentation_Report.pdf - Full Report
customer_segmentation.py - Full Code
customer_data.csv - Raw Dataset
customer_segmented.csv - Segmented Output
segment_summary.csv - Summary Table
▶️ How to Run
pip install pandas scikit-learn matplotlib
python customer_segmentation.py
📈 Visuals
Elbow
Segments
Profile
