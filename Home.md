# previous previous year data:2021
if(length(file_name_previous_previous) == 0) {
  df.previous.previous <- df[0, ]
} else {
  df.previous.previous <- data.table(s3read_using(FUN = read.csv,
              bucket = "bay-breeding-np-nadit-635590664227",
              object = file_name_previous_previous,
              stringsAsFactors = F))
}

df.previous.previous <- df.previous.previous[Yld_Diff_Less100_flag == T]

# previous 4 year data:2020
if(length(file_name_previous_4years) == 0) {
  df.previous.4years <- df[0, ]
} else {
  df.previous.4years <- data.table(s3read_using(FUN = read.csv,
              bucket = "bay-breeding-np-nadit-635590664227",
              object = file_name_previous_4years,
              stringsAsFactors = F))
}

df.previous.4years <- df.previous.4years[Yld_Diff_Less100_flag == T]

# previous 5 year data:2019
if(length(file_name_previous_5years) == 0) {
  df.previous.5years <- df[0, ]
} else {
  df.previous.5years <- data.table(s3read_using(FUN = read.csv,
              bucket = "bay-breeding-np-nadit-635590664227",
              object = file_name_previous_5years,
              stringsAsFactors = F))
}

df.previous.5years <- df.previous.5years[Yld_Diff_Less100_flag == T]


df.five.years <- df %>% 
  select(BR_FIELD_NAME, YIELD_H, Yield_Diff, Win_Lose, Prod_RM_Group, BRAND_GROUP_H, BRAND_NAME_C, BRAND_GROUP_C) %>% 
  bind_rows(
    df.previous %>% 
      select(BR_FIELD_NAME, YIELD_H, Yield_Diff, Win_Lose, Prod_RM_Group, BRAND_GROUP_H, BRAND_NAME_C, BRAND_GROUP_C)
  ) %>% 
  bind_rows(
    df.previous.previous %>% 
      select(BR_FIELD_NAME, YIELD_H, Yield_Diff, Win_Lose, Prod_RM_Group, BRAND_GROUP_H, BRAND_NAME_C, BRAND_GROUP_C)
  ) %>%
  bind_rows(
    df.previous.4years %>% 
      select(BR_FIELD_NAME, YIELD_H, Yield_Diff, Win_Lose, Prod_RM_Group, BRAND_GROUP_H, BRAND_NAME_C, BRAND_GROUP_C)
  ) %>%
  bind_rows(
    df.previous.5years %>% 
      select(BR_FIELD_NAME, YIELD_H, Yield_Diff, Win_Lose, Prod_RM_Group, BRAND_GROUP_H, BRAND_NAME_C, BRAND_GROUP_C)
  )
df.five.years.d.p <- df.five.years[BRAND_GROUP_H == 'Dekalb' & BRAND_GROUP_C == 'Pioneer',]
  

df.rm.five.years.d.p <- generate_summary_tables(df.five.years.d.p, "Prod_RM_Group")
```


# previous year data: 2022
if(length(file_name_previous) == 0) {
  df.previous <- df[0, ]
} else {
  df.previous <- data.table(s3read_using(FUN = read.csv,
              bucket = "bay-breeding-np-nadit-635590664227",
              object = file_name_previous,
              stringsAsFactors = F))
}

# If the column "MST_Diff" exists, process it, otherwise skip
if("MST_Diff" %in% names(df.previous)){
  df.previous <- df.previous[Yld_Diff_Less100_flag == T & MST_Diff == condition_here]
} else {
  df.previous <- df.previous[Yld_Diff_Less100_flag == T]
}

df.previous.d.p <- df.previous[BRAND_GROUP_H == 'Dekalb' & BRAND_GROUP_C == 'Pioneer']
df.rm.previous.d.p <- generate_summary_tables(df.previous.d.p, "Prod_RM_Group")


Error in `[.data.table`(.df, , `:=`(c("yld_adv_sls", "moisture_adv_sls", : object 'MST_Diff' not found
