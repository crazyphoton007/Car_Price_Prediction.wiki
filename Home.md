# create summary tables which can be consumed by plot and table function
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

generate_year_summary_tables <- function(dataframe) {
  dataframe_yr01 <- dataframe[PROJECTED_AGE_H %in% c(0, 1)]
  dataframe_yr01[,c('yld_delta','win_rate_sls','data_points','comparisons_won','num_of_locations','check_yield') := 
         list(mean(Yield_Diff, na.rm = TRUE), 
              sum(Win_Lose)/length(Win_Lose)*100,
              length(Yield_Diff),sum(Win_Lose),length(unique(BR_FIELD_NAME)),mean(YIELD_H)),
         by =c('Prod_RM_Group','PROJECTED_AGE_H')]
  dataframe_yr01 <- unique(dataframe_yr01[, list(Prod_RM_Group,PROJECTED_AGE_H,yld_delta,win_rate_sls, data_points,comparisons_won, num_of_locations, check_yield)])
  dataframe_yr01$Prod_RM_Group <- as.factor(dataframe_yr01$Prod_RM_Group)
  dataframe_yr01$yld_delta <- round(dataframe_yr01$yld_delta,1) 
  dataframe_yr01$win_rate_sls <- round(dataframe_yr01$win_rate_sls,1)
  dataframe_yr01$check_yield <- round(dataframe_yr01$check_yield,1)
  dataframe_yr01 <- dataframe_yr01[num_of_locations >10] %>% mutate(comp_grp = cut(num_of_locations,breaks=c(11,26,51,100,999999999),include.lowest = T, labels = c(1,2,3,4)))
}
```

```{r}
#parameter controlling report axis range and label shift
y_axis_min <- -5
y_axis_max <- 20
#y_label_shift <- 0.6
y_label_shift <- 1
```


```{r plots by sales region and product RM and Age and year 01 and product}
breeding_rm_ps_plot <- function(dataframe, ymin = y_axis_min, ymax = y_axis_max, shift = y_label_shift) {
  gnad_ab_plot <- ggplot(dataframe, aes(y=adv, x=Prod_RM_Group, fill=Product_Stage_H))+ 
      geom_bar(stat="identity",position = position_dodge(preserve = "single"),width = 0.5, color = "gray") + coord_cartesian(ylim = c(ymin, ymax))+ 
      geom_text(aes(x = Prod_RM_Group, y =  if_else(adv>0,adv+y_label_shift,adv-y_label_shift),label=round(adv,1)),  
      #if_else(adv>0,adv+((max(adv)-min(adv))/50),((max(adv)-min(adv))/50)),label = round(adv, 1)),
     # position = position_dodge(width = 0.5), size =2, color = "black",hjust=0.3)+
    position = position_dodge(width = 0.5), size =4, color = "black",hjust=0.3)+
      scale_fill_manual(name="", 
                    labels=c("PR"="Product","ND"="New Deploy"),
                    values=c("PR" = "#009900","ND"= "#99FF66"))+
      ylab("YLD Delta")+
      geom_hline(yintercept=0,size=0.2)+
      theme_bw()+
    #  scale_y_continuous(minor_breaks = seq(0,3, 0.25), breaks = seq(0, 3, 0.5))+
      theme(strip.text= element_text(size = 4, face="bold",color= "blue3",hjust =0),
            legend.title = element_text(size = 10),
            legend.text = element_text(size = 10),
          #  legend.background = element_rect(linetype = "solid",color="black"),
            legend.key.size = unit(1, 'lines'),
            legend.position = ("bottom"),
            axis.title.x=element_blank(), 
            axis.text.x=element_text(angle = 0 , size = 10,face = "bold"),
            plot.title = element_text(size=18, face="bold", color= "black" , hjust = 0.5),
            plot.margin=unit(c(1,1,1,1), "cm"),
            panel.margin=unit(c(.5,.5,.5,.5), "cm"),
            plot.background = element_rect(colour = "black",size =0.5),
            axis.text.y=element_text(size=10, face = "bold"),
            axis.title.y=element_text(size=10,face = "bold"),
            panel.grid.major.x = element_blank(),
            axis.text = element_text(size=23, face = "bold"),
            panel.grid = element_line(colour ="gray",linetype = 2,size = 0.05))
}
# three years plot title
y.overall = ggtitle("2019-2023 Average Yield Advantage \n by Product RM Group")
y.previous = ggtitle("2022 Yield Advantage \n by Product RM Group")
y = ggtitle("2023 Yield Advantage \n by Product RM Group")

df_SR_name <- data.frame("REGION_NAME" = c("South & East Coast","Central Plains","Eastern Corn Belt","Illinois","Midwest","MN/WI","Northern Plains","West"), 
                        "SR_Name" = c("S&E_Coast","C_Plain","E_Belt","IL","Midwest","MN/WI","N_Plain","West"))
# plot for sales region
SReg_plot = function(dataframe, ymin = y_axis_min, ymax = y_axis_max, shift = y_label_shift){
dataframe <- merge(df_SR_name,dataframe, by = "REGION_NAME")
dataframe <- subset(dataframe,select = -c(REGION_NAME))
p1<-  ggplot(dataframe, aes(y=yld_adv_sls, x=SR_Name, fill=comp_grp,label = round(yld_adv_sls, 1)))+
      geom_bar( stat="identity", position = "dodge",width = 0.9, color = "black") +   
      coord_cartesian(ylim = c(ymin, ymax)) + 
      geom_text(aes(x = SR_Name, y = if_else(yld_adv_sls>0,yld_adv_sls+shift, yld_adv_sls-shift)),
      #if_else(yld_adv_sls>0,yld_adv_sls+((max(yld_adv_sls)-min(yld_adv_sls))/20),
                                                 #((max(yld_adv_sls)-min(yld_adv_sls))/20))), 
      position = position_dodge(width = 1), size = 10, color = "black")+
      scale_fill_manual(name="Comparision Group", 
      labels=c("1"="11-25","2"="26-50","3"="51-100","4"="101 and up"),
      values=c("1"= "#C5DDEC", "2"="#81CFEB",      
                        "3"="#3E6AE1","4"= "#3100F5"))+
      ylab("Yield Advantage(bu/acre)")+
      geom_hline(yintercept=0) +
      ggtitle("Yield Advantage by Sales Region")+
      theme_bw()+
    # scale_y_continuous(minor_breaks = seq(0,3, 0.25), breaks = seq(0, 3, 0.5))+
      theme(strip.text.x = element_text(size = 5, face="bold",color= "blue3"),
            legend.position = ("none"),
            axis.title.x=element_blank(), 
            axis.text.x=element_text(angle = 60 , size = 20,face = "bold",vjust = 0.5),
            plot.title = element_text(size=30, face="bold", color= "royalblue3" , hjust = 0.5),
            plot.margin=unit(c(1,1,1,1), "cm"),
            panel.margin=unit(c(.5,.5,.5,.5), "cm"),
            plot.background = element_rect(colour = "black",size =1),
            axis.text.y=element_text(size=20, face = "bold"),
            axis.title.y=element_text(size=25),
            panel.grid.major.x = element_blank(),
            panel.grid = element_line(colour ="gray",linetype = 2,size = 0.1))
return(p1)
}

# plot by product rm group in one year
RM_plot = function(dataframe, ymin = y_axis_min, ymax = y_axis_max, shift = y_label_shift){
p1<-  ggplot(dataframe , aes(y=yld_adv_sls, x=Prod_RM_Group, fill=comp_grp,label = round(yld_adv_sls, 1)))+
      geom_bar( stat="identity", position = "dodge",width = 0.9, color = "black") +  
      coord_cartesian(ylim = c(ymin,ymax)) + 
      geom_text(aes(x = Prod_RM_Group, y = if_else(yld_adv_sls>0,yld_adv_sls+shift, yld_adv_sls-shift)),
      #if_else(yld_adv_sls>0,yld_adv_sls+((max(yld_adv_sls)-min(yld_adv_sls))/12),
                                                 #((max(yld_adv_sls)-min(yld_adv_sls))/12))), 
      position = position_dodge(width = 1), size = 10, color = "black")+
      scale_fill_manual(name="Comparision Group", 
      labels=c("1"="11-25","2"="26-50","3"="51-100","4"="101 and up"),
      values=c("1"= "#C5DDEC", "2"="#81CFEB",      
                        "3"="#3E6AE1","4"= "#3100F5"))+
      ylab("Yield Advantage(bu/acre)")+
      geom_hline(yintercept=0) +
      ggtitle("Yield Advantage by Product RM Group")+
      theme_bw()+
    # scale_y_continuous(minor_breaks = seq(0,3, 0.25), breaks = seq(0, 3, 0.5))+
      theme(strip.text.x = element_text(size = 5, face="bold",color= "blue3"),
            legend.position = ("none"),
            axis.title.x=element_blank(), 
            axis.text.x=element_text(angle = 0 , size = 20,face = "bold",vjust = 0.5),
            plot.title = element_text(size=30, face="bold", color= "royalblue3" , hjust = 0.5),
            plot.margin=unit(c(1,1,1,1), "cm"),
            panel.margin=unit(c(.5,.5,.5,.5), "cm"),
            plot.background = element_rect(colour = "black",size =1),
            axis.text.y=element_text(size=20, face = "bold"),
            axis.title.y=element_text(size=25),
            panel.grid.major.x = element_blank(),
            panel.grid = element_line(colour ="gray",linetype = 2,size = 0.1))
return(p1)
}


# plot by product age 
Age_plot = function(dataframe, ymin = y_axis_min, ymax = y_axis_max, shift = y_label_shift){
  # <- dataframe[PROJECTED_AGE_H != "NA",]
  #dataframe<-dataframe[dataframe$PROJECTED_AGE_H %in% c("1","2","3","4","5","6","7+")]
p1<-  ggplot(dataframe , aes(y=yld_adv_sls, x=PROJECTED_AGE_H, fill=comp_grp,label = round(yld_adv_sls, 1)))+ 
      geom_bar( stat="identity", position = "dodge",width = 0.9, color = "black") + coord_cartesian(ylim = c(ymin, ymax)) +
      geom_text(aes(x = PROJECTED_AGE_H, y = if_else(yld_adv_sls>0,yld_adv_sls+shift, yld_adv_sls-shift)), 
      #if_else(yld_adv_sls>0,yld_adv_sls+((max(yld_adv_sls)-min(yld_adv_sls))/20),
                                                 #((max(yld_adv_sls)-min(yld_adv_sls))/20))), 
      position = position_dodge(width = 1), size = 10, color = "black")+
      scale_fill_manual(name="Comparision Group", 
      labels=c("1"="11-25","2"="26-50","3"="51-100","4"="101 and up"),
      values=c("1"= "#C5DDEC", "2"="#81CFEB",      
                        "3"="#3E6AE1","4"= "#3100F5"))+
      ylab("Yield Advantage(bu/acre)")+
      geom_hline(yintercept=0) +
      ggtitle("Yield Advantage by Product Age")+
      theme_bw()+
    # scale_y_continuous(minor_breaks = seq(0,3, 0.25), breaks = seq(0, 3, 0.5))+
      theme(strip.text.x = element_text(size = 5, face="bold",color= "blue3"),
            legend.position = ("none"),
            axis.title.x=element_blank(), 
            axis.text.x=element_text(angle = 0 , size = 20,face = "bold",vjust = 0.5),
            plot.title = element_text(size=30, face="bold", color= "royalblue3" , hjust = 0.5),
            plot.margin=unit(c(1,1,1,1), "cm"),
            panel.margin=unit(c(.5,.5,.5,.5), "cm"),
            plot.background = element_rect(colour = "black",size =1),
            axis.text.y=element_text(size=20, face = "bold"),
            axis.title.y=element_text(size=25),
            panel.grid.major.x = element_blank(),
            panel.grid = element_line(colour ="gray",linetype = 2,size = 0.1))
return(p1)
}

# plot by product rm and product age
yr01_plot = function(dataframe, ymin = y_axis_min, ymax = y_axis_max, shift = y_label_shift){
  if(nrow(dataframe) >= 1) {
    dataframe <- dataframe %>% 
    select(yld_delta, Prod_RM_Group, PROJECTED_AGE_H) %>% 
    pivot_wider(names_from = PROJECTED_AGE_H, values_from = yld_delta)
    if (!"0" %in% colnames(dataframe)) {
      dataframe$`0` <- NA
    } else if (!"1" %in% colnames(dataframe)) {
      dataframe$`1` <- NA
    }
    dataframe <- dataframe %>% 
    pivot_longer(names_to = "PROJECTED_AGE_H", cols = c("0", "1"), values_to = "yld_delta")
    
  }
  
  p <- ggplot(dataframe,aes(y=yld_delta, x=Prod_RM_Group, fill=PROJECTED_AGE_H,label = round(yld_delta, 1)))+
        geom_bar( stat="identity", position = position_dodge(preserve = "single"),width = 0.9, color = "gray") +  coord_cartesian(ylim = c(ymin, ymax)) +  
        geom_text(aes(x = Prod_RM_Group, y = if_else(yld_delta>0,yld_delta+shift, yld_delta-shift)), 
          #if_else(yld_delta>0,yld_delta+((max(yld_delta)-min(yld_delta))/20),
                                                  #((max(yld_delta)-min(yld_delta))/20))), 
        position = position_dodge(width = 1), size = 10, color = "black")+
        scale_fill_manual(name = "",
                      labels=c("0"="Year0","1"="Year1"),
                      values=c("0" = "#149A40","1"= "#33FA76"))+
        ylab("Yield Advantage (bu/acre)")+
        ggtitle("Yield Advantage for Yr 0 & 1 Products")+
        geom_hline(yintercept=0) +
        theme_bw()+
        theme(strip.text.x = element_text(size = 5, face="bold",color= "blue3"),
              legend.title = element_text(size = 20),
              legend.text = element_text(size = 20),
            #  legend.background = element_rect(linetype = "solid",color="black"),
              legend.key.size = unit(1, 'lines'),
              legend.position = ("bottom"),
              axis.title.x=element_blank(), 
              axis.text.x=element_text(angle = 0 , size = 20,face = "bold"),
              plot.title = element_text(size=30, face="bold", color= "#149A40" , hjust = 0.5),
              plot.margin=unit(c(1,1,1,1), "cm"),
              panel.margin=unit(c(.5,.5,.5,.5), "cm"),
              plot.background = element_rect(colour = "black",size =1),
              axis.text.y=element_text(size=20, face = "bold"),
              axis.title.y=element_text(size=25),
              panel.grid.major.x = element_blank(),
              panel.grid = element_line(colour ="gray",linetype = 2,size = 0.1))
  return(p)
}

# plot by product
Prod_plot = function(dataframe, ymin = y_axis_min, ymax = y_axis_max, shift = y_label_shift){
p1<-  ggplot(dataframe , aes(y=yld_adv_sls, x=PRODUCT_NAME_Alias_H, fill=comp_grp,label = round(yld_adv_sls, 1)))+coord_cartesian(ylim = c(ymin, ymax)) + 
      geom_bar( stat="identity", position = "dodge",width = 0.9, color = "black") +   
      geom_text(aes(x = PRODUCT_NAME_Alias_H, y = if_else(yld_adv_sls>0,yld_adv_sls+ shift, yld_adv_sls-shift)),
      #if_else(yld_adv_sls>0,yld_adv_sls+((max(yld_adv_sls)-min(yld_adv_sls))/20),
                                                #((max(yld_adv_sls)-min(yld_adv_sls))/20))), 
      position = position_dodge(width = 1), size = 6, color = "black")+
      scale_fill_manual(name="Comparision Group", 
      labels=c("1"="11-25","2"="26-50","3"="51-100","4"="101 and up"),
      values=c("1"= "#C5DDEC", "2"="#81CFEB",      
                        "3"="#3E6AE1","4"= "#3100F5"))+
      ylab("Yield Advantage(bu/acre)")+
      geom_hline(yintercept=0) +
      ggtitle("Yield Advantage by Product")+
      theme_bw()+
    # scale_y_continuous(minor_breaks = seq(0,3, 0.25), breaks = seq(0, 3, 0.5))+
      theme(strip.text.x = element_text(size = 5, face="bold",color= "blue3"),
            legend.position = ("none"),
            axis.title.x=element_blank(), 
            axis.text.x=element_text(angle = 60 , size = 20,face = "bold",vjust = 0.5),
            plot.title = element_text(size=30, face="bold", color= "royalblue3" , hjust = 0.5),
            plot.margin=unit(c(1,1,1,1), "cm"),
            panel.margin=unit(c(.5,.5,.5,.5), "cm"),
            plot.background = element_rect(colour = "black",size =1),
            axis.text.y=element_text(size=20, face = "bold"),
            axis.title.y=element_text(size=25),
            panel.grid.major.x = element_blank(),
            panel.grid = element_line(colour ="gray",linetype = 2,size = 0.1))
return(p1)
}
```



```{r tables by sales region etc}
# table by sales region
SReg_table = function(dataframe, original_df){
dataframe <- merge(df_SR_name,dataframe, by = "REGION_NAME")
dataframe <- subset(dataframe,select = -c(comp_grp,REGION_NAME))
if (nrow(dataframe)==0){
cat(paste("No data available by sales region in", "2023,", "number of location <= 10")) } else{ 
  dataframe <- rbind(dataframe,original_df %>% 
    transmute(
      SR_Name = "Grand Total",
      yld_adv_sls = mean(Yield_Diff, na.rm = T) %>% round(1),
      win_rate_sls = ((sum(Win_Lose)/n())*100 )%>% round(1),
      data_points= n(),
      comparisons_won = sum(Win_Lose),
      # moisture_delta = mean(MST_Diff, na.rm =T) %>% round(1),
      num_of_locations = length(unique(BR_FIELD_NAME)),
      check_yield = mean( YIELD_H, na.rm = T) %>% round(1)
    ) %>% distinct() )
  dataframe <- dataframe[order(dataframe$SR_Name),]
  setnames(dataframe,c("Sales Region","Yield Advantage","Win Percentage","Num of Comparisons","Comparisons Won","Num of Locs","Check Yield"))
  setcolorder(dataframe,c(1,6,4,5,7,2,3))
  last_row = nrow(dataframe)
  kable(dataframe,row.names = FALSE)%>% kable_styling(bootstrap_options = c("striped", "hover", "condensed","hold_position",full_width = F,stripe_color = "gray")) %>%
                        add_header_above(c("Sales Region Data"=7), bold = T, background = "myblue3") %>% 
                        row_spec(0,bold = T) %>% row_spec(last_row, color = 'blue') %>% column_spec(2,width = "4em") %>%
                        column_spec(3:4,width = "6.5em") %>%
                        column_spec(5,width = "3.5em") %>% column_spec(6,width = "5em") %>%
                        column_spec(1,width = "8em",border_left = TRUE) %>%
                        column_spec(7,width = "5em",border_right = TRUE) 
                        # column_spec(8,width = "5em",border_right = TRUE)
}

}

# plot by product rm
RM_table = function(dataframe,original_df){
dataframe <- subset(dataframe,select = -comp_grp)
if (nrow(dataframe)==0){
cat(paste("No data available by product RM in", "2023,", "number of location <= 10")) } else{ 
  df <- rbind(dataframe,original_df %>% 
    transmute(
      Prod_RM_Group = "Grand Total",
      yld_adv_sls = mean(Yield_Diff, na.rm = T) %>% round(1),
      win_rate_sls = ((sum(Win_Lose)/n())*100 )%>% round(1),
      data_points= n(),
      comparisons_won = sum(Win_Lose),
      num_of_locations = length(unique(BR_FIELD_NAME)),
      check_yield = mean( YIELD_H, na.rm = T) %>% round(1)
    ) %>% distinct())
    #dataframe <- dataframe[order(dataframe$Product_RM_Group),]
  setnames(df,c("Product RM Group","Yield Advantage","Win Percentage","Num of Comparisons","Comparisons Won","Num of Locs","Check Yield"))
  setcolorder(df,c(1,6,4,5,7,2,3))
  last_row = nrow(df)
  df <- df[order(df$`Product RM Group`), ]
  kable(df,row.names = FALSE)%>% kable_styling(bootstrap_options = c("striped", "hover", "condensed","hold_position",full_width = F,stripe_color = "gray")) %>%
                        add_header_above(c("Product RM Group Data"=7), bold = T, background = "myblue3") %>% 
                        row_spec(0,bold = T) %>% row_spec(last_row, color = 'blue') %>%
                        column_spec(2,width = "4.5em") %>%
                        column_spec(3:4,width = "6.5em") %>%
                        column_spec(5:6,width = "5em") %>%
                        column_spec(1,width = "6em",border_left = TRUE) %>%
                        column_spec(7,width = "5em",border_right = TRUE) 
  }

}

# table by product rm across years
RM_table_year = function(dataframe,y,original_df){
dataframe <- subset(dataframe,select = -comp_grp)
if (nrow(dataframe)==0){
cat(paste0("No data available by product RM in ", y, ", number of location <= 10")) } else if(nrow(generate_summary_tables(df.five.years, by = "Prod_RM_Group")) == 0 & y == "2019-2023") {
  cat(paste("No data available by product RM in", "2019-2023,", "number of location <= 10"))
} else{ 
  df <- rbind(dataframe,original_df %>% 
    transmute(
      Prod_RM_Group = "Grand Total",
      yld_adv_sls = mean(Yield_Diff, na.rm = T) %>% round(1),
      win_rate_sls = ((sum(Win_Lose)/n())*100 )%>% round(1),
      data_points= n(),
      comparisons_won = sum(Win_Lose),
      num_of_locations = length(unique(BR_FIELD_NAME)),
      check_yield = mean( YIELD_H, na.rm = T) %>% round(1)
    ) %>% distinct())
  h1 <- paste(y,"Product RM Group Data",sep=" ")
  myheader <- c(h1 = 7)
  names(myheader) <- c(h1)
  setnames(df,c("Product RM Group","Yield Advantage","Win Percentage","Num of Comparisons","Comparisons Won","Num of Locs","Check Yield"))
  setcolorder(df,c(1,6,4,5,7,2,3))
  last_row = nrow(df)
  df <- df[order(df$`Product RM Group`), ]
  kable(df,row.names = FALSE)%>% kable_styling(bootstrap_options = c("striped", "hover", "condensed","hold_position",full_width = F,stripe_color = "gray")) %>%
                        add_header_above(header = myheader,bold = T, background = "myblue3") %>% 
                        row_spec(0,bold = T) %>% row_spec(last_row, color = 'blue') %>%
                        column_spec(2,width = "4.5em") %>%
                        column_spec(3:4,width = "6.5em") %>%
                        column_spec(5:6,width = "5em") %>%
                        column_spec(1,width = "6em",border_left = TRUE) %>%
                        column_spec(7,width = "5em",border_right = TRUE) 
}

}


# table by age
Age_table = function(dataframe){
dataframe <- subset(dataframe,PROJECTED_AGE_H != "",select = -comp_grp)
if (nrow(dataframe) == 0) {
  cat(paste("No data available by product age in", "2023,", "number of location <= 10"))
} else {
  dataframe$PROJECTED_AGE_H <- as.factor(dataframe$PROJECTED_AGE_H)
  #dataframe$PROJECTED_AGE_H<- factor(dataframe$PROJECTED_AGE_H, levels = c("1","2","3","4","5","6","7+"))
  dataframe <- dataframe[order(dataframe$PROJECTED_AGE_H),]
  setnames(dataframe,c("Age","Yield Advantage","Win Percentage","Num of Comparisons","Comparisons Won","Num of Locs","Check Yield"))
  setcolorder(dataframe,c(1,6,4,5,7,2,3))
  kable(dataframe,row.names = FALSE)%>% kable_styling(bootstrap_options = c("striped", "hover", "condensed","hold_position",full_width = F,stripe_color = "gray")) %>%
                        add_header_above(c("Product Age Data"=7), bold = T, background = "myblue3") %>% 
                        row_spec(0,bold = T) %>% 
                        column_spec(2:4,width = "6em") %>%
                        column_spec(3,width = "7em") %>%
                        column_spec(5:6,width = "5.5em") %>%
                        column_spec(1,width = "3em",border_left = TRUE) %>%
                        column_spec(7,width = "5em",border_right = TRUE) 
}

}


# table by product rm and age
yr01_table = function(dataframe){
dataframe <- subset(dataframe,select = -comp_grp)
if(nrow(dataframe) == 0) {
  cat(paste("No data available by product RM and product age 0, 1 in", "2023,", "\n number of location <= 10"))
} else {
  dataframe$PROJECTED_AGE_H <- as.factor(dataframe$PROJECTED_AGE_H)
  #dataframe <- dataframe %>% dplyr :: arrange(Prod_RM_Group,Prod_RM_Group)
  dataframe <- dataframe[order(dataframe$Prod_RM_Group),]
  #dataframe$PROJECTED_AGE_H<- factor(dataframe$PROJECTED_AGE_H, levels = c("1","2","3","4","5","6","7+"))
  dataframe <- dataframe[order(dataframe$PROJECTED_AGE_H),]
  setnames(dataframe,c("Prod RM Group","Age","Yield Advantage","Win Percentage","Num of Comparisons","Comparisons Won","Num of Locs","Check Yield"))
  setcolorder(dataframe,c(1,2,7,5,6,8,3,4))
  kable(dataframe,row.names = FALSE)%>% kable_styling(bootstrap_options = c("striped", "hover", "condensed","hold_position",full_width = F,stripe_color = "gray")) %>%
                add_header_above(c("Year 0 and 1 Product Data"=8), bold = T, background = "myblue3") %>% 
                        row_spec(0,bold = T) %>% column_spec(2,width = "2.1em") %>%
                        column_spec(3,width = "3.6em") %>%
                        column_spec(7,width = "4.9em") %>%  column_spec(6,width = "3.2em") %>%
                        column_spec(4:5,width = "6.5em") %>%
                        column_spec(1,width = "5.1em",border_left = TRUE) %>%
                        column_spec(8,width = "5.6em",border_right = TRUE) 
}

}
```