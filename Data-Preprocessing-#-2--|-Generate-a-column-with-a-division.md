## Use Case : Calculating ratios without returning an error in case of NAN or zero values

Context | df1 & df1 two dataframes already defined. We want to divide the values contained in two columns in df1 & df2 where the denominator might be zero or NaN. 

### Define the lambda function to handle division with a zero or NaN denominator
`safe_division = lambda x, y: x / y if pd.notnull(y) and y != 0 else x`

### Apply the function to create a new column in df1
`df1['division_result'] = df1.apply(lambda row: safe_division(row['col1'], row['col2']), axis=1)`

## When to use ?

## Financial Analysis:

Calculating financial ratios like Price-to-Earnings (P/E) ratio, where earnings might be zero or missing for some companies.

Computing profit margins (profit / revenue) where some entries might have zero revenue.

## Real Estate Data Processing:

Calculating price per square meter (price / area) for properties, where some properties might have missing or zero area data.

## Scientific Data Analysis:

Computing rates or velocities (e.g., distance / time) in experimental data, where time measurements could be zero or missing.

## Economic Indicators:

Calculating per capita metrics (e.g., GDP per capita) where population data might be missing for some regions.

## Marketing Analytics:

Computing conversion rates (conversions / impressions) in advertising data, where some ads might have zero impressions.