# current year data: 2023
df<- data.table(s3read_using(FUN = read.csv,
              bucket = "bay-breeding-np-nadit-635590664227",
              object = file_name,
              stringsAsFactors = F,
              )
              )

#df <- df[0, ]
df <- df[Yld_Diff_Less100_flag == T & (RM_Diff_2_Flag == T | RM_Diff_2_Flag == 'TRUE')]
df.d.p <- df[BRAND_GROUP_H == 'Dekalb' & BRAND_GROUP_C == 'Pioneer']
df.rm.d.p <- generate_summary_tables(df.d.p, by = "Prod_RM_Group")


# previous year data:2021
if(length(file_name_previous) == 0) {
  df.previous <- df[0, ]
} else {
  df.previous<- data.table(s3read_using(FUN = read.csv,
              bucket = "bay-breeding-np-nadit-635590664227",
              object = file_name_previous,
              stringsAsFactors = F))
  
}
df.previous <- df.previous[Yld_Diff_Less100_flag == T]
df.previous.d.p <- df.previous[BRAND_GROUP_H == 'Dekalb' & BRAND_GROUP_C == 'Pioneer']
df.rm.previous.d.p<- generate_summary_tables(df.previous.d.p, "Prod_RM_Group")



Error in `[.data.table`(.df, , `:=`(c("yld_adv_sls", "moisture_adv_sls", : object 'MST_Diff' not found
```



# previous year data:2022
if(length(file_name_previous) == 0) {
  df.previous <- df[0, ]
} else {
  df.previous<- data.table(s3read_using(FUN = read.csv,
              bucket = "bay-breeding-np-nadit-635590664227",
              object = file_name_previous,
              stringsAsFactors = F))
}

df.previous <- df.previous[Yld_Diff_Less100_flag == T]
df.previous.d.p <- df.previous[BRAND_GROUP_H == 'Dekalb' & BRAND_GROUP_C == 'Pioneer']

# Check if 'MST_Diff' column exists, if not, add it with default values (e.g., NA)
if(!"MST_Diff" %in% names(df.previous.d.p)) {
  df.previous.d.p[, MST_Diff := NA]
}

df.rm.previous.d.p<- generate_summary_tables(df.previous.d.p, "Prod_RM_Group")
