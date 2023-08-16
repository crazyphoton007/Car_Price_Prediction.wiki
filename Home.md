title: "NA Soy Commercial Product Performance Review"
subtitle: <h1>North America Soybeans</h1>
date: "`r format(Sys.time(), '%B, %d %Y')`"
header-includes:
- \usepackage{makecell}   
- \usepackage{ulem}   
- \usepackage{trimspaces}  
- \usepackage{environ} 
- \usepackage{threeparttablex}
- \usepackage{threeparttable}
- \usepackage{varwidth}
- \usepackage{tabu}
- \usepackage{pdflscape}
- \usepackage{colortbl}
- \usepackage{wrapfig}
- \usepackage{multirow}
- \usepackage{float}
- \usepackage{xcolor}
- \usepackage{titling}
- \usepackage{array}
- \pretitle{\begin{center}\LARGE\includegraphics[width=4cm]{bayer_logo.png}\\[\bigskipamount]}
- \posttitle{\end{center}}
- \usepackage{fancyhdr}
- \pagestyle{fancy}
- \fancyhf{}
- \rhead{\includegraphics[width = .05\textwidth]{bayer_logo.png}}
- \fancyhead[CO,CE]{\textcolor{red}{Bayer Crop Science Confidential}}
output:
  pdf_document
always_allow_html: yes
mainfont: Arial
fontsize: 10pt 
toc: false
indent: true 
geometry: margin=0.7in
---
\definecolor{table1}{HTML}{D9DFE1}
\definecolor{table2}{HTML}{C5DDEC}
\definecolor{table3}{HTML}{81CFEB}
\definecolor{table4}{HTML}{3E6AE1}
\definecolor{table5}{HTML}{3100F5}
\definecolor{myblue3}{HTML}{DAE5F9}
```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = FALSE)
knitr::opts_chunk$set(message = FALSE)
knitr::opts_chunk$set(warning = FALSE)
knitr::opts_chunk$set(comment = '')
#install.packages("fontspec")
#install.packages("data.table")
#install.packages("bit64")
#install.packages("ggplot2")
#install.packages("xtable")
#install.packages("kableExtra")
#install.packages("gridExtra")
#install.packages("dplyr")
#install.packages("devtools")
#install.packages("ggpubr")
#install.packages("aws.s3")
#install.packages('tinytex')
library(tinytex)
tinytex::install_tinytex()
tinytex::tlmgr_update()
library(tidyverse)
library(readxl)
library(dplyr)
library(data.table) 
library(bit64)
library(ggplot2)
library(xtable)
library(gridExtra)
library(kableExtra)
library(ggpubr)
library(grid)
library(aws.s3)

options(scipen=999) 
```

\tableofcontents

\pagebreak

\center

\subsection{Commercial Brand Performance vs Competitor}

\vspace{0.3em}

\Large __North America Soybeans__

\vspace{0.07em}
\small

\begin{flushleft}
Below is the most recent Bayer Brand Advantage data for North America Soybeans based on commercial trials. \end{flushleft}
\begin{flushleft} The report provides a volume weighted measure of how Bayer branded commercial products perform relative to competitor commercial products in all types of commercial trials looking at like vs like as well as all vs all trait packages (RR2Xtend and XtendFlex). \end{flushleft}
\begin{flushleft} Analysis Methods: \end{flushleft}

  * Data comparisions generated for each test/location
  * All brand vs competitor comparisions at each location included, but limited to within +0.2/-0.2 days maturity based on the brand product RM
  * Yield advantages are weighted based on the occurance frequency of each comparison (comparisons with more locations add more to the overall advantage)
  * Data was utilized from all locations within the designated region or grouping
  * All commercial trial types with harvest data are included
  * Bars on graphs and rows in tables are only included if more than 4 locations of data is available
  * Yield difference greater or smaller than 15 bu/acre is removed

```{r fig.height=5,fig.width=5,fig.align="center"}
#######################Generating the bar color legend################
legend.loc=data.frame('Location_Range'=c('5-10','11-25','26-50','51-100','101 and up'), 'Color'=c("   ","   ","   ","   ","   "))

colnames.style = colnames_style(linewidth = 2,size = 10, fill = NA, linecolor = "grey80" )
tbody.style = tbody_style(size = 8, fill = NA, linewidth = 2, linecolor = 'grey80')
fillcolor=c("#D9DFE1","#C5DDEC","#81CFEB","#3E6AE1","#3100F5")

p.legend=ggtexttable(
  legend.loc, 
  rows = NULL, 
  theme=ttheme(
               colnames.style = colnames.style,
               tbody.style = tbody.style,
               padding = unit(c(1,1.4), "line")
               )
  )

for( i in 2:6){
  p.legend = table_cell_bg(p.legend, column =2, row = i, fill = fillcolor[i-1], color="grey80")
}

top=tableGrob("Bar Color Legend", 
              theme = ttheme_minimal(
                base_size = 12,
                padding = unit(c(1,1,1,1), "lines"),
                plot.margin= unit(c(1, 1, 1, 1), "lines"),
                core = list(fg_params=list(font=2))
                )
              )

grid.arrange(top=top,p.legend,nrow=2)
```

```{r}
#parameter controlling report axis range and label shift
y_axis_min <- -3
y_axis_max <- 5
y_label_shift <- 0.4
```

```{r}
# breeding win rate plot
generate_breeding_win_rate_by_protection <- function(dataframe) {
  gnad_plot <- ggplot(dataframe , aes(y=win_rate_sls, x=CM_Trait_H, fill=Product_Stage_H,label = round(win_rate_sls, 1)))+ coord_cartesian(ylim = c(0,80)) +
            geom_bar( stat="identity",position = position_dodge(preserve = "single"),width = 0.5, color = "gray") +
      geom_text(aes(x = CM_Trait_H, y = if_else(win_rate_sls>0,win_rate_sls+3,3)),
     # if_else(win_rate_sls>0,win_rate_sls+((max(win_rate_sls)-min(win_rate_sls))/10),
                                                 #((max(win_rate_sls)-min(win_rate_sls))/10))),
                    #  if_else(win_rate_sls>0,win_rate_sls+5,5)),
      position = position_dodge(width = 0.5), size =5, color = "black")+
      scale_fill_manual(name="Product type",
                    labels=c("PR"="Product","ND"="New Deploy"),
                    values=c("PR" = "goldenrod2","ND"= "lightgoldenrod2"))+
      ylab("% Win Rate")+
      geom_hline(yintercept=0,size=0.2) +
      theme_bw()+
    #  scale_y_continuous(minor_breaks = seq(0,3, 0.25), breaks = seq(0, 3, 0.5))+
      theme(strip.text.x = element_text(size = 5, face="bold",color= "blue3"),
            legend.title = element_text(size = 10),
            legend.text = element_text(size = 10),
          #  legend.background = element_rect(linetype = "solid",color="black"),
            legend.key.size = unit(1, 'lines'),
            legend.position = ("bottom"),
            axis.title.x=element_blank(),
            axis.text.x=element_text(angle = 0 , size = 10,face = "bold",vjust = 0.5),
            plot.title = element_text(size=8, face="bold", color= "black" , hjust = 0.5),
            plot.margin=unit(c(1,1,1,1), "cm"),
            panel.spacing=unit(c(.5,.5,.5,.5), "cm"),
            plot.background = element_rect(colour = "black",size =0.5),
            axis.text.y=element_text(size=10, face = "bold"),
            axis.title.y=element_text(size=10,face = "bold"),
            panel.grid.major = element_blank(),
            panel.grid = element_line(colour ="gray",linetype = 2,size = 0.05))
}


# breeding product rm plot
generate_breeding_yield_advantage_by_productRM <- function(dataframe, ymin = y_axis_min, ymax = y_axis_max, shift = y_label_shift) {
  gnad_plot1 <- ggplot(dataframe , aes(y=yld_delta, x=Prod_RM_Group, fill=Product_Stage_H,label = round(yld_delta, 1)))+coord_cartesian(ylim = c(ymin, ymax)) +
      geom_bar(stat="identity",position = position_dodge(preserve = "single"),width = 0.5, color = "gray") +
      geom_text(aes(x = Prod_RM_Group, y = if_else(yld_delta>=0,yld_delta+shift, yld_delta-shift)),
        #if_else(yld_delta>0,yld_delta+((max(yld_delta)-min(yld_delta))/20),
                                                 #((max(yld_delta)-min(yld_delta))/20))),
      position = position_dodge(width = 0.6), size = 2, color = "black")+
      scale_fill_manual(name="Product type",
                    labels=c("PR"="Product","ND"="New Deploy"),
                    values=c("PR" = "navy","ND"= "slategray2"))+
      ylab("YLD Delta")+
      geom_hline(yintercept=0,size=0.2) +
      theme_bw()+
    #  scale_y_continuous(minor_breaks = seq(0,3, 0.25), breaks = seq(0, 3, 0.5))+
      theme(strip.text.x = element_text(size = 5, face="bold",color= "blue3"),
            legend.title = element_text(size = 10),
            legend.text = element_text(size = 10),
          # legend.background = element_rect(linetype = "solid",color="black"),
            legend.key.size = unit(1, 'lines'),
            legend.position = ("bottom"),
            axis.title.x=element_blank(),
            axis.text.x=element_text(angle = 0 , size = 10,face = "bold",vjust = 0.5),
            plot.title = element_text(size=10, face="bold", color= "black" , hjust = 0.5),
            plot.margin=unit(c(1,1,1,1), "cm"),
            panel.spacing=unit(c(.5,.5,.5,.5), "cm"),
            plot.background = element_rect(colour = "black",size =1),
            axis.text.y=element_text(size=10, face = "bold"),
            axis.title.y=element_text(size=10),
            panel.grid.major = element_blank(),
            panel.grid = element_line(colour ="gray",linetype = 2,size = 0.05))
} 

# breeding product rm table
generate_breeding_locations_by_productRM_table <- function(dataframe, title = NULL) {
  genadvPS <- dataframe
  genadvPS<- genadvPS[order(genadvPS$Prod_RM_Group),]
  genadvPS <- genadvPS[,c(-2)]
  genadvPS [,2:4][is.na(genadvPS [,2:4])] <- " "
  setnames(genadvPS,c("Product RM Group","Locations","Unique Comparisons","Individual Comparisons"))
  if (nrow(genadvPS) == 0) {
    cat("No data available by Product RM")
  } else {
    my_header = c(4)
    names(my_header) = c(title)
    kable(genadvPS,row.names = FALSE)%>% kable_styling(bootstrap_options=c("striped","hover","condensed","center",full_width = F, font_size = 0.5)) %>% 
      add_header_above(my_header, bold = T, background = "myblue3") %>% 
           column_spec(2:3,width = "8em") %>%   column_spec(1,width = "8em",border_left = TRUE) %>% 
           column_spec(4,width = "8em",border_right = TRUE) %>%  row_spec(0,bold = T) 
  }
}


# commercial sales region plot
df_SR_name <- data.frame("REGION_NAME" = c("South & East Coast","Central Plains","Eastern Corn Belt","Illinois","Midwest","MN/WI","Northern Plains","West","Total"), 
                        "SR_Name" = c("S&E_Coast","C_Plain","E_Belt","IL","Midwest","MN/WI","N_Plain","West","Total"))
df_SR_name$SR_Name <- factor(df_SR_name$SR_Name, levels = c("C_Plain","E_Belt","IL","Midwest","MN/WI","N_Plain","S&E_Coast","West","Total"))
sls_plot = function(dataframe, ymin = y_axis_min, ymax = y_axis_max, shift = y_label_shift){
dataframe <- merge(df_SR_name,dataframe, by = "REGION_NAME")
dataframe <- subset(dataframe,select = -c(REGION_NAME))
dataframe$SR_Name <- factor(dataframe$SR_Name, levels = c("C_Plain","E_Belt","IL","Midwest","MN/WI","N_Plain","S&E_Coast","West","Total"))
p1<-  ggplot(dataframe , aes(y=yld_adv_sls, x=SR_Name, fill=comp_grp,label = round(yld_adv_sls, 1)))+ coord_cartesian(ylim = c(ymin,ymax)) +
      geom_bar( stat="identity", position = "dodge",width = 0.9, color = "black") +   
      geom_text(aes(x = SR_Name, y = if_else(yld_adv_sls>0,yld_adv_sls+shift,yld_adv_sls - shift)),
      #if_else(yld_adv_sls>0,yld_adv_sls+((max(yld_adv_sls)-min(yld_adv_sls))/2),
                                                 #((max(yld_adv_sls)-min(yld_adv_sls))/2))), 
      position = position_dodge(width = 1), size = 4, color = "black")+
      scale_fill_manual(name="Comparision Group", 
      labels=c("1"="5-10","2"="11-25","3"="26-50","4"="51-100","5"="101 and up"),
      values=c("1" = "#D9DFE1","2"= "#C5DDEC", "3"="#81CFEB",      
                        "4"="#3E6AE1","5"= "#3100F5"))+
      ylab("Yield Advantage(bu/acre)")+
      geom_hline(yintercept=0) +
      theme_bw()+
    # scale_y_continuous(minor_breaks = seq(0,3, 0.25), breaks = seq(0, 3, 0.5))+
      theme(strip.text.x = element_text(size = 5, face="bold",color= "blue3"),
            #legend.title = element_text(size = 15),
            #legend.text = element_text(size = 15),
            #legend.background = element_rect(linetype = "solid",color="black"),
            #legend.key.size = unit(2, 'lines'),
            legend.position = ("none"),
            axis.title.x=element_blank(), 
            axis.text.x=element_text(angle = 60 , size = 20,face = "bold",vjust = 0.5),
            plot.title = element_text(size=30, face="bold", color= "royalblue3" , hjust = 0.5),
            plot.margin=unit(c(1,1,1,1), "cm"),
            panel.spacing=unit(c(.5,.5,.5,.5), "cm"),
            plot.background = element_rect(colour = "black",size =1),
            axis.text.y=element_text(size=20, face = "bold"),
            axis.title.y=element_text(size=25),
            panel.grid.major.x = element_blank(),
            panel.grid = element_line(colour ="gray",linetype = 2,size = 0.1))
return(p1)
}
y = ggtitle("2023 Soy Yield Advantage \n by Sales Region")
y.previous = ggtitle("2022 Soy Yield Advantage \n by Sales Region")
y.three.years = ggtitle("2020-2023 Soy Yield Advantage \n by Sales Region")

# commercial product rm plot
mat_plot = function(dataframe, ymin = y_axis_min, ymax = y_axis_max, shift = y_label_shift){
dataframe$Prod_RM_Group<- factor(dataframe$Prod_RM_Group, levels = c("00","0","1","2","3","4","5","6","7+", "Total"))
p2 <- ggplot(dataframe, aes(y=yld_adv_mat, x=Prod_RM_Group, fill=comp_grp_mat,label = round(yld_adv_mat, 1)))+ coord_cartesian(ylim = c(ymin,ymax)) +
  geom_bar(stat="identity", position = "dodge",width = 0.9, color = "black") +   
 # ylim(round(min(df.mat$yld_adv_mat) -1), round(max(df.mat$yld_adv_mat) + 1)) +
  geom_text(aes(x = Prod_RM_Group, y =  if_else(yld_adv_mat>0,yld_adv_mat+shift,yld_adv_mat-shift)),
         # if_else(yld_adv_mat>0,yld_adv_mat+((max(yld_adv_mat)-min(yld_adv_mat))/5),((max(yld_adv_mat)-min(yld_adv_mat))/5))), 
  position = position_dodge(width = 1), size = 4, color = "black")+
  scale_fill_manual(name="Comparision Group", 
                    labels=c("1"="5-10","2"="11-25","3"="26-50","4"="51-100","5"="101 and up"),
                    values=c("1" = "#D9DFE1","2"= "#C5DDEC", "3"="#81CFEB",      
                        "4"="#3E6AE1","5"= "#3100F5"))+
  ylab("Yield Advantage(bu/acre)")+
  geom_hline(yintercept=0) +
 # ggtitle("2018 Yield Advantage by Maturity Group")+
  theme_bw()+
  theme(strip.text.x = element_text(size = 15, face="bold",color= "blue3"),
       #legend.title = element_text(size = 15),
       #legend.text = element_text(size = 15),
       #legend.background = element_rect(linetype = "solid",color="black"),
       #legend.key.size = unit(2, 'lines'),
        legend.position = ("none"),
        axis.title.x=element_blank(), 
        axis.text.x=element_text(angle = 0 , size = 20, face = "bold"),
        plot.title = element_text(size=30, face="bold", color= "royalblue3" , hjust = 0.5),
        plot.margin=unit(c(1,1,1,1), "cm"),
        panel.spacing=unit(c(.5,.5,.5,.5), "cm"),
       #plot.margin = rep(unit(0,"null"),4),
       #panel.margin = unit(0,"null"),
        plot.background = element_rect(colour = "black",size =1),
        axis.text.y=element_text(size=20, face = "bold"),
        axis.title.y=element_text(size=25),
        panel.grid.major.x = element_blank(),
        panel.grid = element_line(colour ="gray",linetype = 2,size = 0.1))

return(p2)
}
ym = ggtitle("2023 Soy Yield Advantage \n by Maturity Group ")
ym.previous = ggtitle("2022 Soy Yield Advantage \n by Maturity Group ")
ym.three.years = ggtitle("2020-2023 Soy Yield Advantage \n by Maturity Group ")

# commercial product age plot
age_plot = function(dataframe, ymin = y_axis_min, ymax = y_axis_max, shift = y_label_shift){
#dataframe <- dataframe[!is.na(dataframe$PROJECTED_AGE)]
dataframe$PROJECTED_AGE<- factor(dataframe$PROJECTED_AGE)
p3 <- ggplot(dataframe, aes(y=yld_adv_age, x=PROJECTED_AGE, fill=comp_grp,label = round(yld_adv_age, 1)))+ coord_cartesian(ylim = c(ymin,ymax)) +
  geom_bar(stat="identity", position = "dodge",width = 0.9, color = "black") +   
 # ylim(round(min(df.mat$yld_adv_mat) -1), round(max(df.mat$yld_adv_mat) + 1)) +
  geom_text(aes(x = PROJECTED_AGE, y =  if_else(yld_adv_age>0,yld_adv_age+shift, yld_adv_age - shift)),
         # if_else(yld_adv_mat>0,yld_adv_mat+((max(yld_adv_mat)-min(yld_adv_mat))/5),((max(yld_adv_mat)-min(yld_adv_mat))/5))), 
  position = position_dodge(width = 1), size = 4, color = "black")+
  scale_fill_manual(name="Comparision Group", 
                    labels=c("1"="5-10","2"="11-25","3"="26-50","4"="51-100","5"="101 and up"),
                    values=c("1" = "#D9DFE1","2"= "#C5DDEC", "3"="#81CFEB",      
                        "4"="#3E6AE1","5"= "#3100F5"))+ 
  ylab("Yield Advantage(bu/acre)")+
  geom_hline(yintercept=0) +
  ggtitle("2023 Yield Advantage \n by Product Age")+
  theme_bw()+
  theme(strip.text.x = element_text(size = 15, face="bold",color= "blue3"),
       #legend.title = element_text(size = 15),
       #legend.text = element_text(size = 15),
       #legend.background = element_rect(linetype = "solid",color="black"),
       #legend.key.size = unit(2, 'lines'),
        legend.position = ("none"),
        axis.title.x=element_blank(), 
        axis.text.x=element_text(angle = 0 , size = 20, face = "bold"),
        plot.title = element_text(size=30, face="bold", color= "royalblue3" , hjust = 0.5),
        plot.margin=unit(c(1,1,1,1), "cm"),
        panel.spacing=unit(c(.5,.5,.5,.5), "cm"),
       #plot.margin = rep(unit(0,"null"),4),
       #panel.margin = unit(0,"null"),
        plot.background = element_rect(colour = "black",size =1),
        axis.text.y=element_text(size=20, face = "bold"),
        axis.title.y=element_text(size=25),
        panel.grid.major.x = element_blank(),
        panel.grid = element_line(colour ="gray",linetype = 2,size = 0.1))

return(p3)
}

```


```{r}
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
    setnames(dataframe,c("Product RM Group","Yield Advantage","Win Percentage","Num of Comparisons","Comparisons Won","Num of Locs","Check Yield"))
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
    setnames(dataframe,c("Age","Yield Advantage","Win Percentage","Num of Comparisons","Comparisons Won","Num of Locs","Check Yield"))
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