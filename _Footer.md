Data Preprocessing | Task # 1 | Create a binary column comparing values between 2 columns

df1 & df1 two dataframes already defined. We want to compare two columns in df1 & df2 to know exactly how many rows matched and how many didn't.

`df1['new_column'] = df1['col1'].apply(lambda x: 1 if x in df2['col1'].values else 0)`