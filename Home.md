# commercial sales region table
sls_table = function(dataframe,y){
  if(nrow(dataframe) == 0) {
    message <- paste0("No data available by sales region in ", y, ", number of location < 5")
  } else if(nrow(generate_summary_tables(dfS.three.years)$region) == 0 & y == "2020-2023") {
    message <- paste0("No data available by sales region in ", "2020-2023", ", number of location < 5")
  } 
  else {
    dataframe$yld_adv_sls <- round(dataframe$yld_adv_sls,1) 
    dataframe$win_rate_sls <- round(dataframe$win_rate_sls,1)
    dataframe$check_yield <- round(dataframe$check_yield,1)
    dataframe <- merge(df_SR_name,dataframe, by = "REGION_NAME")
    dataframe <- subset(dataframe,select = -c(comp_grp,REGION_NAME))
    dataframe <- dataframe[order(dataframe$SR_Name),]
    #dataframe <- dataframe[order(dataframe$REGION_NAME),]
    h1 <- paste(y,"Sales Region Data",sep=" ")
    myheader <- c(h1 = 7)
    names(myheader) <- c(h1)
    #dataframe <- orderBy(~ REGION_NAME, dataframe)
    setnames(dataframe,c("Sales Region","Yield Advantage","Win Percentage","Num of Comparisons","Moisture Delta","Num of Locs","Check Yield"))
    setcolorder(dataframe,c(1,6,4,5,7,2,3))
    last_row = nrow(dataframe)
    kable(dataframe,row.names = FALSE)%>% kable_styling(bootstrap_options = c("striped", "hover", "condensed","hold_position",full_width = F,stripe_color = "gray")) %>%
                          add_header_above(header = myheader, bold = T, background = "myblue3") %>% 
                             row_spec(0,bold = T) %>% row_spec(last_row,bold = TRUE,color = 'blue') %>% 
                             column_spec(2:4,width = "6em") %>%
                             column_spec(3,width = "7em") %>%
                             column_spec(5:6,width = "5.5em") %>%
                             column_spec(1,width = "8em",border_left = TRUE) %>%
                             column_spec(7,width = "5em",border_right = TRUE) 

  }
}

# commercial product rm plot
mat_table = function(dataframe,y){
  if(nrow(dataframe) == 0) {
    message <- paste0("No data available by product MG in ", y, ", number of location < 5")
  } else if(nrow(generate_summary_tables(dfS.three.years)$RM) == 0 & y == "2020-2023") {
    message <- paste0("No data available by product MG in ", "2020-2023", ", number of location < 5")
  } else {
    h1 <- paste(y,"Product Maturity Group Data",sep=" ")
    myheader <- c(h1 = 7)
    names(myheader) <- c(h1)
    dataframe <- dataframe[order(dataframe$Prod_RM_Group),]
    dataframe$yld_adv_mat <- round(dataframe$yld_adv_mat,1) 
    dataframe$win_rate_mat <- round(dataframe$win_rate_mat,1)
    dataframe$check_yield_mat <- round(dataframe$check_yield_mat,1)
    dataframe <- subset(dataframe,select = -comp_grp_mat)
    setnames(dataframe,c("Product RM Group","Yield Advantage","Win Percentage","Num of Comparisons","Moisture Delta","Num of Locs","Check Yield"))
    setcolorder(dataframe,c(1,6,4,5,7,2,3))
    last_row = nrow(dataframe)
    kable(dataframe,row.names = FALSE)%>% kable_styling(bootstrap_options=c("striped","hover","condensed","hold_position",full_width = F, font_size = 0.3)) %>% 
    add_header_above(header = myheader, bold = T, background = "myblue3") %>% 
             column_spec(2:6,width = "6em") %>%   column_spec(1,width = "6em",border_left = TRUE) %>% column_spec(3,width = "7em") %>% 
             column_spec(7,width = "5em",border_right = TRUE) %>%  row_spec(0,bold = T) %>% row_spec(last_row,bold = TRUE,color = 'blue')
  } 

}


# commercial product age plot
age_table = function(dataframe){
  if(nrow(dataframe) == 0) {
    message <- paste0("No data available by product Age in ", "2023", ", number of location < 5")
  } else {
    dataframe <- subset(dataframe,PROJECTED_AGE != "",select = -comp_grp)
    dataframe$PROJECTED_AGE <- as.factor(dataframe$PROJECTED_AGE)
    #dataframe$PROJECTED_AGE<- factor(dataframe$PROJECTED_AGE, levels = c("1","2","3","4","5","6","7+"))
    dataframe <- dataframe[order(dataframe$PROJECTED_AGE),]
    setnames(dataframe,c("Age","Yield Advantage","Win Percentage","Num of Comparisons","Moisture Delta","Num of Locs","Check Yield"))
    setcolorder(dataframe,c(1,6,4,5,7,2,3))
    kable(dataframe,row.names = FALSE)%>% kable_styling(bootstrap_options = c("striped", "hover", "condensed","hold_position",full_width = F,stripe_color = "gray")) %>%
                          add_header_above(c("2023 Product Age Data"=7), bold = T, background = "myblue3") %>% 
                          row_spec(0,bold = T) %>% 
                          column_spec(2:4,width = "6em") %>%
                          column_spec(3,width = "7em") %>%
                          column_spec(5:6,width = "5.5em") %>%
                          column_spec(1,width = "3em",border_left = TRUE) %>%
                          column_spec(7,width = "5em",border_right = TRUE)
  }
 
}
```

```{r}
# from raw data to summarized table
generate_summary_tables <- function(.df, age = FALSE) {
  .df$Prod_RM_Group <- gsub("'","",.df$Prod_RM_Group)
  .df.yld <- data.table(.df %>% filter(Yld_Diff_Less15_flag == T))
  .df.total <- list("Total",mean(.df.yld$Yield_Diff),(sum(.df.yld$Win_Lose)/length(.df.yld$Win_Lose)*100),
                 length(.df.yld$Yield_Diff),sum(.df.yld$Win_Lose),length(unique(.df.yld$BR_FIELD_NAME)),
                 mean(.df.yld$YIELD_H))
  .df.yld[,c('yld_adv_sls','win_rate_sls','data_points','comparisons_won','num_of_locations','check_yield') := 
         list(mean(Yield_Diff, na.rm = TRUE), 
              sum(Win_Lose)/length(Win_Lose)*100,
              length(Yield_Diff),sum(Win_Lose),length(unique(BR_FIELD_NAME)),mean(YIELD_H)),
          by = 'REGION_NAME']
  .df.sls <- unique(.df.yld[, list(REGION_NAME, yld_adv_sls,win_rate_sls, data_points,comparisons_won, num_of_locations, check_yield)])
  .df.sls <- rbind(.df.sls,.df.total)
  .df.sls$yld_adv_sls <- round(.df.sls$yld_adv_sls,1) 
  .df.sls$win_rate_sls <- round(.df.sls$win_rate_sls,1)
  .df.sls$check_yield <- round(.df.sls$check_yield,1)
  .df.sls<- .df.sls[num_of_locations >=5] %>% mutate(comp_grp = cut(num_of_locations,breaks=c(5,11,26,51,100,999999999),include.lowest = T, labels = c(1,2,3,4,5)))
  
  .df.yld.mat <-.df.yld[,c('yld_adv_mat','win_rate_mat','data_points_mat','comparisons_won_mat','num_of_locations_mat',
  'check_yield_mat') := list(mean(Yield_Diff, na.rm = TRUE), 
                sum(Win_Lose)/length(Win_Lose)*100,
                length(Yield_Diff), sum(Win_Lose),length(unique(BR_FIELD_NAME)),mean(YIELD_H)),
            by = 'Prod_RM_Group']
  .df.mat <- unique(.df.yld.mat[,list(Prod_RM_Group, yld_adv_mat,win_rate_mat, data_points_mat,comparisons_won_mat, num_of_locations_mat,check_yield_mat)])
  .df.mat$yld_adv_mat <- round(.df.mat$yld_adv_mat,1) 
  .df.mat$win_rate_mat <- round(.df.mat$win_rate_mat,1)
  .df.mat$check_yield_mat <- round(.df.mat$check_yield_mat,1)
  .df.mat <- rbind(.df.mat,.df.total)
  .df.mat<- .df.mat[num_of_locations_mat >=5] %>% mutate(comp_grp_mat = cut(num_of_locations_mat,breaks=c(5,11,26,51,100,999999999),include.lowest = T, labels = c(1,2,3,4,5)))
  
  if (age) {
    .df.age <-.df.yld[,c('yld_adv_age','win_rate_age','data_points_age','comparisons_won_age','num_of_locations_age',
'check_yield_age') := list(mean(Yield_Diff, na.rm = TRUE), 
              sum(Win_Lose)/length(Win_Lose)*100,
              length(Yield_Diff), sum(Win_Lose),length(unique(BR_FIELD_NAME)),mean(YIELD_H)),
          by = 'PROJECTED_AGE']
    .df.age <- .df.age[PROJECTED_AGE %in% c(0,1,2,3,4,5)]
    .df.age <- unique(.df.age[,list(PROJECTED_AGE, yld_adv_age,win_rate_age, data_points_age,comparisons_won_age, num_of_locations_age,check_yield_age)])
    .df.age$yld_adv_age <- round(.df.age$yld_adv_age,1) 
    .df.age$win_rate_age<- round(.df.age$win_rate_age,1)
    .df.age$check_yield_age <- round(.df.age$check_yield_age,1)
    .df.age<- .df.age[num_of_locations_age >=5] %>% mutate(comp_grp = cut(num_of_locations_age,breaks=c(5,11,26,51,100,999999999),include.lowest = T, labels = c(1,2,3,4,5)))
    return(list("region" = .df.sls, "RM" = .df.mat, "age" = .df.age))
  }
  return(list("region" = .df.sls, "RM" = .df.mat))
}
```




```{r}
# combined region, product rm, product age plot
region_rm_age_plots <- function(df_current_year, df_previous_year = NULL, df_three_years = NULL, current_year_region_title = y, previous_year_region_title = y.previous, three_years_region_title = y.three.years,current_year_rm_title = ym, previous_year_rm_title = ym.previous, three_years_rm_title = ym.three.years, ncols = 2, nrows = 3, years_display = 2) {
  if (years_display == 3) {
    grid.arrange(
    sls_plot(df_current_year$region) + current_year_region_title,
    sls_plot(df_previous_year$region) + previous_year_region_title,
    sls_plot(df_three_years$region) + three_years_region_title + theme(plot.title = element_text(size = 25, face = "bold")),
    mat_plot(df_current_year$RM) + current_year_rm_title,
    mat_plot(df_previous_year$RM) + previous_year_rm_title,
    mat_plot(df_three_years$RM) + three_years_rm_title + theme(plot.title = element_text(size = 25, face = "bold")),
    age_plot(df_current_year$age),
    nrow = nrows,
    ncol = ncols
  )
  } else if (years_display == 2) {
    grid.arrange(
    sls_plot(df_current_year$region) + current_year_region_title,
    sls_plot(df_previous_year$region) + previous_year_region_title,
    mat_plot(df_current_year$RM) + current_year_rm_title,
    mat_plot(df_previous_year$RM) + previous_year_rm_title,
    age_plot(df_current_year$age),
    nrow = nrows,
    ncol = ncols
  )
  } else if (years_display == 1) {
    grid.arrange(
      sls_plot(df_current_year$region) + current_year_region_title,
      mat_plot(df_current_year$RM) + current_year_rm_title,
      age_plot(df_current_year$age),
      nrow = nrows,
      ncol = ncols
    )
  } else {
    stop("years_display must in 1 or 2 or 3")
  }
  
}

# combined sales region, product rm, product age plot
region_rm_age_tables <- function(df_current_year, df_previous_year = NULL, df_three_years = NULL, current_year = 2023, previous_year = 2022, three_years = "2020-2023", years_display = 2) 
  {
  if (years_display == 3) {
    list(region_current = sls_table(df_current_year$region, current_year),
  rm_current = mat_table(df_current_year$RM, current_year),
  region_previous = sls_table(df_previous_year$region, previous_year),
  rm_previous = mat_table(df_previous_year$RM, previous_year),
  region_three_years = sls_table(df_three_years$region, three_years),
  rm_three_years = mat_table(df_three_years$RM, three_years),
  age_current = age_table(df_current_year$age))
  }
  else if (years_display == 2) {
    list(region_current = sls_table(df_current_year$region, current_year),
  rm_current = mat_table(df_current_year$RM, current_year),
  region_previous = sls_table(df_previous_year$region, previous_year),
  rm_previous = mat_table(df_previous_year$RM, previous_year),
  age_current = age_table(df_current_year$age))
  } else if (years_display == 1) {
    list(
      region_current = sls_table(df_current_year$region, current_year),
      rm_current = mat_table(df_current_year$RM, current_year),
      age_current = age_table(df_current_year$age)
    )
  } else {
    stop("years_display must be in 1 or 2 or 3")
  }
  } 


```




```{r data}
date_to_week_mapping <- s3read_using(
  read.csv, 
  bucket = "bay-breeding-np-nadit-635590664227",
  object = "projects/nabd/commercial_report/soybean/inputfiles/commercial_2023/soybean_date_to_week_mapping.csv",
  stringsAsFactors = F
)

generate_current_week_filename <- function(bucket = "bay-breeding-np-nadit-635590664227", folder, date_to_week_mapping) {
  
  date_to_week_mapping$date <- lubridate::mdy(date_to_week_mapping$date)
  this_week <- date_to_week_mapping %>% 
    filter(
      date == format(Sys.time(), "%Y-%m-%d"))
    
  
  this_week <- this_week[1, 2]
  
  # overwrite this week for testing
  # this_week <- "week98"
  
  list_objects <- get_bucket_df(bucket = bucket,
           prefix = folder)
  keys <- list_objects$Key
  keys_no_extension <- tools::file_path_sans_ext(keys)
  key <- keys[str_sub(keys_no_extension, -7, -1) == this_week]
  if(length(key) == 1) {
    return(key)
  } else if (length(key) > 1) {
    stop("mutiple week data available")
  }
  return(key)
}



file_name <- generate_current_week_filename(folder = "projects/nabd/commercial_report/soybean/soy_H2H_2023_weeklydata/",
                                            date_to_week_mapping = date_to_week_mapping)

file_name_previous <- generate_current_week_filename(folder = "projects/nabd/commercial_report/soybean/soy_H2H_2021_weeklydata/",
                                                     date_to_week_mapping = date_to_week_mapping)

file_name_previous_yr3 <- generate_current_week_filename(folder = "projects/nabd/commercial_report/soybean/soy_H2H_2020_weeklydata/",
                                                     date_to_week_mapping = date_to_week_mapping)

file_name_previous_yr4 <- generate_current_week_filename(folder = "projects/nabd/commercial_report/soybean/soy_H2H_2019_weeklydata/",
                                                     date_to_week_mapping = date_to_week_mapping)

# file_name_previous_yr5 <- generate_current_week_filename(folder = "projects/nabd/commercial_report/soybean/soy_H2H_2018_weeklydata/",
#                                                      date_to_week_mapping = date_to_week_mapping)

dfS <- s3read_using(FUN = read.csv,
              bucket = "bay-breeding-np-nadit-635590664227",
              object = file_name, 
              stringsAsFactors = F)


if(length(file_name_previous) == 0) {
  dfS.previous <- dfS[0, ]
} else {
  dfS.previous <- s3read_using(FUN = read.csv,
              bucket = "bay-breeding-np-nadit-635590664227",
              object = file_name_previous, stringsAsFactors = F)
}

if(length(file_name_previous_yr3) == 0) {
  dfS.previous.yr3 <- dfS[0, ]
} else {
  dfS.previous.yr3 <- s3read_using(FUN = read.csv,
              bucket = "bay-breeding-np-nadit-635590664227",
              object = file_name_previous_yr3, stringsAsFactors = F)
}

if(length(file_name_previous_yr4) == 0) {
  dfS.previous.yr4 <- dfS[0, ]
} else {
  dfS.previous.yr4 <- s3read_using(FUN = read.csv,
              bucket = "bay-breeding-np-nadit-635590664227",
              object = file_name_previous_yr4, stringsAsFactors = F)
}

# if(length(file_name_previous_yr5) == 0) {
#   dfS.previous.yr5 <- dfS[0, ]
# } else {
#   dfS.previous.yr5 <- s3read_using(FUN = read.csv,
#               bucket = "bay-breeding-np-nadit-635590664227",
#               object = file_name_previous_yr5, stringsAsFactors = F)
# }

#dfS <- dfS[0, ]
dfS.three.years <- dfS %>% 
  select(CROP_NAME, SEASON_YEAR, PLANTING_DATE, TEST_SET_STAGE, TEST_SET_NAME, REGION_NAME, HARVEST_TYPE_NAME,
         SUBCOUNTRY_NAME, SUBSUBCOUNTRY_NAME, BR_LOCN_NAME, BR_FIELD_NAME, REP_IS_RELINQUISHED, IS_IRRIGATED, PREVIOUS_CROP_NAME,
         ENTRY_NUM_H, PRODUCT_NAME_H, CM_TRAIT_H, CM_Trait_Group_H, BRAND_NAME_H, BRAND_GROUP_H, CM_RM_H,
         YIELD_H, ENTRY_NUM_C, PRODUCT_NAME_C, CM_TRAIT_C, CM_Trait_Group_C, BRAND_NAME_C, BRAND_GROUP_C,
         CM_RM_C, YIELD_C, RM_Diff, Yield_Diff, Win_Lose, Yld_Diff_Less15_flag, Prod_RM_Group, 
         CM_Trait_Matched_Flag) %>% 
  bind_rows(
    dfS.previous %>% 
      select(CROP_NAME, SEASON_YEAR, PLANTING_DATE, TEST_SET_STAGE, TEST_SET_NAME, REGION_NAME, HARVEST_TYPE_NAME,
         SUBCOUNTRY_NAME, SUBSUBCOUNTRY_NAME, BR_LOCN_NAME, BR_FIELD_NAME, REP_IS_RELINQUISHED, IS_IRRIGATED, PREVIOUS_CROP_NAME,
         ENTRY_NUM_H, PRODUCT_NAME_H, CM_TRAIT_H, CM_Trait_Group_H, BRAND_NAME_H, BRAND_GROUP_H, CM_RM_H,
         YIELD_H, ENTRY_NUM_C, PRODUCT_NAME_C, CM_TRAIT_C, CM_Trait_Group_C, BRAND_NAME_C, BRAND_GROUP_C,
         CM_RM_C, YIELD_C, RM_Diff, Yield_Diff, Win_Lose, Yld_Diff_Less15_flag, Prod_RM_Group, 
         CM_Trait_Matched_Flag)
  ) %>% 
  bind_rows(
    dfS.previous.yr3 %>% 
      select(CROP_NAME, SEASON_YEAR, PLANTING_DATE, TEST_SET_STAGE, TEST_SET_NAME, REGION_NAME, HARVEST_TYPE_NAME,
         SUBCOUNTRY_NAME, SUBSUBCOUNTRY_NAME, BR_LOCN_NAME, BR_FIELD_NAME, REP_IS_RELINQUISHED, IS_IRRIGATED, PREVIOUS_CROP_NAME,
         ENTRY_NUM_H, PRODUCT_NAME_H, CM_TRAIT_H, CM_Trait_Group_H, BRAND_NAME_H, BRAND_GROUP_H, CM_RM_H,
         YIELD_H, ENTRY_NUM_C, PRODUCT_NAME_C, CM_TRAIT_C, CM_Trait_Group_C, BRAND_NAME_C, BRAND_GROUP_C,
         CM_RM_C, YIELD_C, RM_Diff, Yield_Diff, Win_Lose, Yld_Diff_Less15_flag, Prod_RM_Group, 
         CM_Trait_Matched_Flag)
  ) %>% 
  bind_rows(
    dfS.previous.yr4 %>% 
      select(CROP_NAME, SEASON_YEAR, PLANTING_DATE, TEST_SET_STAGE, TEST_SET_NAME, REGION_NAME, HARVEST_TYPE_NAME,
         SUBCOUNTRY_NAME, SUBSUBCOUNTRY_NAME, BR_LOCN_NAME, BR_FIELD_NAME, REP_IS_RELINQUISHED, IS_IRRIGATED, PREVIOUS_CROP_NAME,
         ENTRY_NUM_H, PRODUCT_NAME_H, CM_TRAIT_H, CM_Trait_Group_H, BRAND_NAME_H, BRAND_GROUP_H, CM_RM_H,
         YIELD_H, ENTRY_NUM_C, PRODUCT_NAME_C, CM_TRAIT_C, CM_Trait_Group_C, BRAND_NAME_C, BRAND_GROUP_C,
         CM_RM_C, YIELD_C, RM_Diff, Yield_Diff, Win_Lose, Yld_Diff_Less15_flag, Prod_RM_Group, 
         CM_Trait_Matched_Flag)
   ) # %>% 
  # bind_rows(
  #   dfS.previous.yr5 %>% 
  #     select(CROP_NAME, SEASON_YEAR, PLANTING_DATE, TEST_SET_STAGE, TEST_SET_NAME, REGION_NAME, HARVEST_TYPE_NAME,
  #        SUBCOUNTRY_NAME, SUBSUBCOUNTRY_NAME, BR_LOCN_NAME, BR_FIELD_NAME, REP_IS_RELINQUISHED, IS_IRRIGATED, PREVIOUS_CROP_NAME,
  #        ENTRY_NUM_H, PRODUCT_NAME_H, CM_TRAIT_H, CM_Trait_Group_H, BRAND_NAME_H, BRAND_GROUP_H, CM_RM_H,
  #        YIELD_H, ENTRY_NUM_C, PRODUCT_NAME_C, CM_TRAIT_C, CM_Trait_Group_C, BRAND_NAME_C, BRAND_GROUP_C,
  #        CM_RM_C, YIELD_C, RM_Diff, Yield_Diff, Win_Lose, Yld_Diff_Less15_flag, Prod_RM_Group, 
  #        CM_Trait_Matched_Flag)
  # )


dfS <- as.data.table(dfS)
dfS.previous <- as.data.table(dfS.previous)
dfS.three.years <- as.data.table(dfS.three.years)

# to map XtendFlex trait with common term across years
# > unique(dfS$CM_Trait_Group_H)
# [1] "XF"     "RR2X"   "ENLIST"

# > unique(dfS.previous$CM_Trait_Group_H)
# [1] "HT3"  "RR2X" "N/A" 

# > unique(dfS.three.years$CM_Trait_Group_H)
# [1] "XF"     "RR2X"   "ENLIST" "HT3"    "N/A"   
dfS.previous[, CM_Trait_Group_H := ifelse(CM_Trait_Group_H == 'HT3', 'XF', CM_Trait_Group_H)]
dfS.previous[, CM_Trait_Group_C := ifelse(CM_Trait_Group_C == 'HT3', 'XF', CM_Trait_Group_C)]
dfS.three.years[, CM_Trait_Group_H := ifelse(CM_Trait_Group_H == 'HT3', 'XF', CM_Trait_Group_H)]
dfS.three.years[, CM_Trait_Group_C := ifelse(CM_Trait_Group_C == 'HT3', 'XF', CM_Trait_Group_C)]