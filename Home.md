df.d.p.1 -> df.d.p
df.d.p.1[,"Dummy_year"] <- 2023
df.rm.d.p <- generate_summary_tables_moisture(df.d.p.1, by = "Prod_RM_Group", )