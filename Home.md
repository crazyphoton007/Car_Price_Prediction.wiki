generate_summary_tables <- function(.df, by) {
  
  .df[,c('yld_adv_sls','win_rate_sls','data_points','comparisons_won','num_of_locations','check_yield') := 
         list(mean(Yield_Diff, na.rm = TRUE), 
              sum(Win_Lose)/length(Win_Lose)*100,
              length(Yield_Diff),sum(Win_Lose),length(unique(BR_FIELD_NAME)),mean(YIELD_H)),
          by = by]
  .df <- .df[!is.na(.df[[by]]), ]
  sel_cols <- c(by, c('yld_adv_sls','win_rate_sls','data_points','comparisons_won','num_of_locations','check_yield'))
  .df.rm <- unique(.df[, ..sel_cols])
  .df.rm[[by]] <- as.factor(.df.rm[[by]])
  .df.rm$yld_adv_sls <- round(.df.rm$yld_adv_sls,1) 
  .df.rm$win_rate_sls <- round(.df.rm$win_rate_sls,1)
  .df.rm$check_yield <- round(.df.rm$check_yield,1)
  .df.rm <- .df.rm[num_of_locations > 10] %>% mutate(comp_grp = cut(num_of_locations,breaks=c(11,26,51,100,999999999),include.lowest = T, labels = c(1,2,3,4)))
}

generate_summary_tables <- function(.df, by) {


.df[,c('yld_adv_sls','win_rate_sls','data_points','moisture_adv_sls','num_of_locations','check_yield') :=
list(mean(Yield_Diff, na.rm = TRUE),
sum(Win_Lose)/length(Win_Lose)*100,
length(Yield_Diff),mean(MST_Diff, na.rm = TRUE),length(unique(BR_FIELD_NAME)),mean(YIELD_H)),
by = by]


.df <- .df[!is.na(.df[[by]]), ]
sel_cols <- c(by, c('yld_adv_sls','win_rate_sls','data_points','moisture_adv_sls','num_of_locations','check_yield'))
.df.rm <- unique(.df[, ..sel_cols])
.df.rm[[by]] <- as.factor(.df.rm[[by]])
.df.rm$yld_adv_sls <- round(.df.rm$yld_adv_sls,1)
.df.rm$moisture_adv_sls <- round(.df.rm$moisture_adv_sls,1)
.df.rm$check_yield <- round(.df.rm$check_yield,1)
.df.rm <- .df.rm[num_of_locations > 10] %>% mutate(comp_grp = cut(num_of_locations,breaks=c(11,26,51,100,999999999),include.lowest = T, labels = c(1,2,3,4)))
}


