# E-commerce Customer Analytics Dashboard 🛍️📊

[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://ecommerce-customer-analytic-cr64rjdfxfme5tl4ddggfo.streamlit.app/)

## 🚀 Live Demo
**[View Interactive Dashboard](https://ecommerce-customer-analytic-cr64rjdfxfme5tl4ddggfo.streamlit.app/)** | **[Download Final Report](reports/Final%20analysis.pdf)**

---

## 📋 Project Overview

This comprehensive e-commerce customer analytics project transforms raw transactional data into actionable business insights through advanced data science techniques. The project delivers customer segmentation, churn prediction, and customer lifetime value forecasting through an interactive dashboard.

### 🎯 Key Business Objectives
- **Customer Segmentation**: Identify distinct customer groups for targeted marketing
- **Churn Prediction**: Proactively identify at-risk customers
- **Revenue Forecasting**: Predict customer lifetime value for strategic planning
- **Business Intelligence**: Create actionable insights through interactive visualizations

---

## 🛠️ Technologies & Skills Demonstrated

### **Programming Languages**
- ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
- ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
- ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

### **Data Science & Machine Learning**
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computing
- **Scikit-learn** - Machine learning algorithms
- **Lifetimes** - Customer lifetime value modeling
- **Random Forest Classifier** - Churn prediction
- **K-Means Clustering** - Customer segmentation
- **RFM Analysis** - Customer behavior quantification

### **Data Visualization & Frontend**
- **Streamlit** - Interactive web applications
- **HTML5** - Dashboard structure and layout
- **CSS3** - Custom styling and responsive design
- **Plotly** - Interactive visualizations
- **Matplotlib** - Static plotting
- **Seaborn** - Statistical data visualization

### **Statistical Analysis**
- **Beta-Geometric/Gamma-Gamma Model** - CLV prediction
- **Feature Importance Analysis** - Model interpretation
- **Elbow Method** - Optimal cluster determination
- **Descriptive Statistics** - Data exploration

### **Development Tools**
- **Jupyter Notebooks** - Data exploration and prototyping
- **Git** - Version control
- **GitHub** - Code repository and project showcase
- **Virtual Environments** - Dependency management

---

## 📁 Project Structure

```
ECOMMERCE-CUSTOMER-ANALYTIC/
├── 📁 .venv/                          # Virtual environment
├── 📁 dashboard/                      # Streamlit Application
│   └── 📄 app.py                      # Main dashboard application
├── 📁 data/                          # Data Management
│   └── 📁 processed/                  # Clean, analysis-ready data
│       ├── 📊 churn_analysis.csv      # Churn prediction results
│       ├── 📊 clv_predictions.csv     # Customer lifetime value predictions
│       └── 📊 segment_summary.csv     # Customer segmentation results
├── 📁 notebook/                      # Analysis & Development
│   ├── 📓 01_data_exploration.ipynb   # Data exploration and EDA
│   ├── 🖼️ churn_feature_importance.png # Feature importance visualization
│   └── 🖼️ elbow_curve.png            # K-means cluster optimization
├── 📁 reports/                       # Project Documentation
│   ├── 🖼️ churn prediction.jpg       # Churn analysis visualization
│   ├── 📄 Final analysis.pdf         # Comprehensive project report
│   └── 🖼️ k-mean.jpg                # Customer segmentation visualization
├── 📁 venv/                          # Alternative virtual environment
├── 📄 .gitignore                     # Git ignore rules
└── 📄 requirements.txt               # Python dependencies
```

---

## 🔍 Methodology & Technical Approach

### **Phase 1: Data Foundation & Preprocessing**
- **Data Cleaning**: Handled missing values, removed invalid transactions
- **Feature Engineering**: Created `TotalPrice`, calculated RFM metrics
- **Data Quality**: Ensured consistency and removed outliers
- **ETL Pipeline**: Structured data processing workflow

### **Phase 2: Customer Segmentation (RFM Analysis)**
- **Recency**: Days since last purchase
- **Frequency**: Number of transactions
- **Monetary**: Total customer spend
- **K-Means Clustering**: Segmented customers into 4 groups:
  - 🏆 **Champions**: High value, recent customers
  - 💎 **Loyalists**: Consistent, valuable customers  
  - 👥 **Regular Customers**: Average engagement
  - 😴 **Lost Customers**: Inactive, at-risk segment

### **Phase 3: Predictive Analytics**

#### **Customer Lifetime Value (CLV)**
- **Model**: Beta-Geometric/Gamma-Gamma (BG/BB)
- **Library**: Lifetimes
- **Prediction Window**: 90-day revenue forecast
- **Applications**: Budget allocation, customer prioritization

#### **Churn Prediction**
- **Algorithm**: Random Forest Classifier
- **Key Features**: Recency (most important), Frequency, Monetary
- **Output**: Churn probability scores
- **Business Impact**: Proactive retention strategies

### **Phase 4: Interactive Dashboard Development**
- **Framework**: Streamlit
- **Frontend Technologies**: HTML5, CSS3 for custom styling
- **Visualizations**: Plotly interactive charts
- **Features**:
  - Real-time KPI monitoring
  - Customer segment analysis
  - Revenue trend analysis
  - Predictive insights display
  - Interactive filtering capabilities
  - Responsive design with custom CSS

---

## 📊 Key Findings & Business Impact

### **Customer Segmentation Results**
- **Champions (25%)**: Generate 60% of revenue
- **Loyalists (20%)**: Consistent monthly purchasers
- **Regular Customers (35%)**: Growth opportunity segment
- **Lost Customers (20%)**: Require win-back campaigns

### **Predictive Model Performance**
- **CLV Model**: Accurate 90-day revenue predictions
- **Churn Model**: 85%+ accuracy in identifying at-risk customers
- **Feature Insights**: Recency is 3x more predictive than frequency

---

## 🚀 Quick Start Guide

### **Prerequisites**
```bash
Python 3.8+
pip or conda package manager
```

### **Installation & Setup**
1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/ecommerce-customer-analytic.git
   cd ecommerce-customer-analytic
   ```

2. **Create virtual environment:**
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Launch dashboard:**
   ```bash
   streamlit run dashboard/app.py
   ```

### **Data Exploration**
```bash
jupyter notebook notebook/01_data_exploration.ipynb
```

---

## 📈 Dashboard Features

- **📊 Executive KPI Dashboard**: Revenue, customers, conversion metrics
- **👥 Customer Segmentation**: Interactive segment analysis
- **🔮 Predictive Analytics**: CLV and churn predictions
- **📅 Time Series Analysis**: Revenue trends and seasonality
- **🎯 Actionable Insights**: Data-driven recommendations

---

## 🎓 Skills Showcase

This project demonstrates proficiency in:

### **Data Science Pipeline**
- End-to-end project execution
- Data cleaning and preprocessing
- Exploratory data analysis (EDA)
- Statistical modeling
- Machine learning implementation

### **Business Intelligence**
- Customer analytics
- Revenue optimization
- Segmentation strategies
- Predictive modeling for business

### **Software Engineering**
- Clean, modular code structure
- Version control with Git
- Virtual environment management
- Documentation and reporting

### **Data Visualization & Frontend Development**
- Interactive dashboard development
- HTML5 structure and semantics
- CSS3 styling and responsive design
- Statistical visualization
- Business reporting
- User experience design

---

## 📄 Documentation

- **[Final Analysis Report](reports/Final%20analysis.pdf)**: Comprehensive project documentation
- **[Data Exploration Notebook](notebook/01_data_exploration.ipynb)**: Detailed EDA process
- **[Visualizations](reports/)**: Key charts and model outputs

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

### **Development Setup**
1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📞 Contact & Connect

**Pradeep Tiwari** - [tiwaripradeep9575@gmail.com](mailto:tiwaripradeep9575@gmail.com)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pradeep-tiwari-84a735230/)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Pradeep0410-03)

**Project Link**: [https://github.com/yourusername/ecommerce-customer-analytic](https://github.com/yourusername/ecommerce-customer-analytic)

---


## 🙏 Acknowledgments

- Dataset sourced from UCI Machine Learning Repository
- Lifetimes library for CLV modeling
- Streamlit community for dashboard framework
- Open source data science community

---

*⭐ If you found this project helpful, please consider giving it a star!*
