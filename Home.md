# previous previous year data:2020
if(length(file_name_previous_previous) == 0) {
  df.previous.previous <- df[0, ]
} else {
  df.previous.previous <- data.table(s3read_using(FUN = read.csv,
              bucket = "bay-breeding-np-nadit-635590664227",
              object = file_name_previous_previous,
              stringsAsFactors = F))
}

df.previous.previous <- df.previous.previous[Yld_Diff_Less100_flag == T]

# previous 4 year data:2019
if(length(file_name_previous_4years) == 0) {
  df.previous.4years <- df[0, ]
} else {
  df.previous.4years <- data.table(s3read_using(FUN = read.csv,
              bucket = "bay-breeding-np-nadit-635590664227",
              object = file_name_previous_4years,
              stringsAsFactors = F))
}

df.previous.4years <- df.previous.4years[Yld_Diff_Less100_flag == T]

# previous 5 year data:2018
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