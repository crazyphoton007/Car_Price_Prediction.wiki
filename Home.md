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