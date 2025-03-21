# Data Preprocessing | Task # 1 | Create a bolean column comparing values between 2 columns

## Use Case : Identifying Missing or Mismatched Data

_df1 & df1 two dataframes already defined. We want to compare two columns in df1 & df2 to know exactly how many rows matched and how many didn't._

`df1['new_column'] = df1['col1'].apply(lambda x: 1 if x in df2['col1'].values else 0)`

When to use ?

### Customer Data Analysis:

In customer relationship management (CRM) systems, you might use this to compare customer IDs across different databases or time periods to track customer retention or churn.

### Financial Data Reconciliation:

When comparing financial transactions across different systems or time periods, this method can help identify matching and non-matching entries.

### Inventory Management:

In retail or warehouse management, you could use this to compare product codes between current inventory and historical sales data.

### Data Deduplication:

This approach can be used as a first step in identifying potential duplicate records across different datasets.

### Time Series Analysis:

When dealing with time series data, you might use this to flag data points that exist in one time period but not in another.

### ETL (Extract, Transform, Load) Processes:

During data integration processes, this technique can be used to validate data consistency across different sources before merging them.

### A/B Testing Analysis:

In A/B testing scenarios, you could use this to quickly identify which test subjects appear in both control and test groups.
