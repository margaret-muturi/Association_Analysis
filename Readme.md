# Market Basket Analysis Using Apriori Algorithm

## Project Overview

This project applies Association Rule Mining using the Apriori Algorithm to uncover purchasing patterns from bookshop transaction data.

The objective is to identify products that are frequently purchased together and generate actionable business insights that can support:

* Cross-selling opportunities
* Product bundling strategies
* Inventory planning
* Store layout optimization
* Marketing promotions

The analysis was performed using Python, Pandas, and Mlxtend.

---

## Business Problem

Retail businesses often collect large volumes of transaction data but struggle to identify hidden relationships between products.

This project seeks to answer questions such as:

* Which products are frequently purchased together?
* Which products drive additional purchases?
* What cross-selling opportunities exist?
* Which products should be stocked more aggressively?

---

## Dataset

The dataset consists of transactional sales records containing:

* Transaction Number
* Customer Information
* Product Purchased

Each transaction may contain multiple products.

Customer information was excluded from the analysis since the focus was on product purchasing behavior rather than customer segmentation.

---

## Project Workflow

### 1. Data Preparation

The raw sales data was imported from Excel and cleaned using Pandas.

Key steps included:

* Removing unnecessary columns
* Renaming fields for consistency
* Extracting transaction-product pairs
* Grouping products by transaction

### 2. Product Standardization

Many products appeared under multiple naming variations.

Examples:

* Permanent Marker
* Marker Pen
* Marker

were standardized into a single category:

* Marker Pen

A custom product-cleaning function was developed to:

* Normalize product names
* Remove inconsistencies
* Group similar products into common categories

This significantly improved the quality and interpretability of the association rules.

### 3. Transaction Basket Creation

Products were grouped into baskets based on Transaction ID.

Example:

| Transaction ID | Products                   |
| -------------- | -------------------------- |
| T001           | Exercise Book, Pen, Pencil |
| T002           | Ream Papers, Stapler       |

Duplicate products within the same transaction were removed since the Apriori algorithm focuses on product presence rather than quantity.

### 4. One-Hot Encoding

The transaction baskets were transformed into a binary matrix using TransactionEncoder.

Example:

| Transaction | Pen | Pencil | Exercise Book |
| ----------- | --- | ------ | ------------- |
| T001        | 1   | 1      | 1             |
| T002        | 0   | 0      | 0             |

### 5. Frequent Itemset Mining

The Apriori algorithm was applied to identify frequently occurring item combinations.

Support thresholds used:

* 10% support for identifying core products
* 1% support for deeper association analysis

### 6. Association Rule Generation

Association rules were generated using:

* Support
* Confidence
* Lift

Metrics Interpretation:

**Support**

* Frequency of occurrence of an itemset within all transactions.

**Confidence**

* Probability that Product B is purchased when Product A is purchased.

**Lift**

* Strength of the relationship beyond random chance.

Lift > 1 indicates a positive association.

### 7. Rule Deduplication

Association rule outputs often generate duplicate directional rules such as:

* A → B
* B → A

A custom rule-pair identification process was implemented to remove duplicate bidirectional relationships and improve interpretability.

---

## Key Findings

### Most Frequently Purchased Products

The analysis revealed that the following products appeared most frequently across transactions:

* Exercise Books
* Ream Papers
* Tapes
* Pens
* Pencils

These products represent core inventory items and should receive priority stocking.

### Cross-Selling Opportunities

High-confidence and high-lift association rules revealed products that are frequently purchased together.

These combinations provide opportunities for:

* Product bundling
* Promotional campaigns
* Recommendation systems

### Store Layout Optimization

Products with strong associations can be positioned near one another to increase basket size and encourage impulse purchases.

### Hidden Product Relationships

Some product combinations appeared infrequently but demonstrated strong lift values, indicating niche but highly predictive purchasing patterns.

---

## Visualizations

The project includes several visual analytics:

### Top Products by Support

Horizontal bar chart showing the most frequently purchased items.

### Top Association Rules by Lift

Bar chart highlighting the strongest product relationships.

### Support vs Confidence Scatter Plot

Visualizes:

* Support
* Confidence
* Lift

Lift is represented through marker size and color.

### Association Network Graph

Network visualization showing product relationships and rule strengths.

Edge labels display:

* Lift
* Confidence

This provides an intuitive representation of purchasing behavior across products.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Mlxtend
* NetworkX
* Jupyter Notebook

---

## Project Structure

```text
├── Market_Basket_Analysis.ipynb
├── productclean_utils.py
├── Support_Vs_Confidence_Scatterplot.png
├── association_network_graph.png
├── association_network_graph_by_lift.png
├── README.md
```

---

## Business Value

The insights generated from this analysis can support:

* Inventory management
* Product placement decisions
* Cross-selling strategies
* Promotional planning
* Revenue growth initiatives

By understanding which products customers purchase together, businesses can make more informed merchandising and marketing decisions.

---

## Author

Margaret Wairimu

Data Analyst | Statistics Graduate | Python & SQL Enthusiast
