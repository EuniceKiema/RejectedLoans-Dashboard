# RejectedLoans-Dashboard
Power BI dashboard analyzing rejected loan applications by DTI, risk score, employment length, and state

## 📊 Project Overview

This Power BI dashboard analyzes rejected loan applications to identify patterns and key factors contributing to loan rejections. The analysis explores relationships between loan rejections and borrower characteristics including debt-to-income ratio, risk score, employment length, and geographic location.

**Dataset**: 755,474 rejected loan records

## 🎯 Business Questions Addressed

- How does debt-to-income ratio impact loan rejection rates?
- What is the distribution of rejected loans by risk score?
- Which employment length groups have the highest rejection rates?
- How do rejection rates vary by state?
- What are the multi-dimensional patterns across DTI, risk score, and employment length?

## 📈 Dashboard Features

| Feature | Description |
|---------|-------------|
| **DTI Bucket Analysis** | Clustered column chart showing rejections by High/Mid/Low DTI |
| **Risk Score Analysis** | Column chart visualizing rejections by risk score category |
| **Employment Length Trends** | Line chart tracking rejections across employment tenures |
| **Geographic Distribution** | Bubble map showing rejection counts by state |
| **Multi-dimensional Matrix** | Heatmap-style matrix with conditional formatting |
| **Year Filter** | Slicer for filtering by application year |

## 🛠️ Technical Details

### Data Processing
- **Row Count**: 755,474 records
- **Columns**: 12 fields including financial and demographic data
- **Data Cleaning**: Performed in Power Query including:
  - DTI Bucket calculation (High: >20%, Mid: 10-20%, Low: <10%)
  - Risk Score Bucket calculation from numeric scores
  - Employment Length sorting with custom sort order

### Visuals Used
- Clustered Column Charts (2)
- Line Chart
- Map Visualization with zoom
- Matrix with conditional formatting (Data bars)
- Slicer for filtering

### DAX Measures
```dax
// Application Year extraction
Application Year = YEAR('RejectedLoans'[Application Date])

// Count of Rejected Loans (default aggregation)
Count of Rejections = COUNT('RejectedLoans'[Rejected Loans])
