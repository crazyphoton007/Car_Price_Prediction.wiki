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
    setnames(dataframe,c("Sales Region","Yield Advantage","Win Percentage","Num of Comparisons","Comparisons Won","Num of Locs","Check Yield"))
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