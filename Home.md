library(data.table) 
#install.packages("bit64")
library(bit64)
library(aws.s3)
# disable sicentific notation
options(scipen=999) 
#install.packages("readxl")
library(readxl)
library(dplyr)

####################################################################################
#read in H2H data file provided by CM team
#td.data <- fread("TD_2019_Soy_Product_Performance_2019-09-13_original.csv")
#dfBucket <- get_bucket_df("bay-breeding-np-nadit-635590664227", "projects/nabd/commercial_report/commercial_H2H/TD_2019_Soy")
#dfBucket <- dfBucket %>% mutate(date = substr(dfBucket$LastModified,1,10))
#dfBucket$date <- gsub("-","",dfBucket$date)
#objectpath <- dfBucket %>% filter(date == max(date)) %>% select(c(Key))
date_to_week_mapping <- s3read_using(
  read.csv, 
  bucket = "bay-breeding-np-nadit-635590664227",
  # object = "projects/nabd/commercial_report/soybean/inputfiles/commercial_2022/soybean_date_to_week_mapping.csv",
  object = "projects/nabd/commercial_report/soybean/inputfiles/commercial_2023/soybean_date_to_week_mapping.csv",
  stringsAsFactors = F
)
date_to_week_mapping$date <- lubridate::mdy(date_to_week_mapping$date)
this_week <- date_to_week_mapping %>% 
  filter(
    date == format(Sys.time(), "%Y-%m-%d") 
  )
this_week <- this_week[1, 2]

# overwrite this week for testing
#this_week <- "week98"

td.data <- unique(data.table(s3read_using(FUN = read.csv,
                                          bucket = "bay-breeding-np-nadit-635590664227",
                                          # object = "projects/nabd/commercial_report/commercial_H2H/TD_2022_Soy_Product_Performance_original.csv")))
                                          object = "projects/nabd/commercial_report/commercial_H2H/TD_2023_Soy_Product_Performance_original.csv")))

head.comp.brand.lst <- unique(unique(data.table(s3read_using( FUN = read.csv,
                                                              bucket = "bay-breeding-np-nadit-635590664227",
                                                              # object = "projects/nabd/commercial_report/soybean/inputfiles/commercial_2022/Licensee_2022_soy.csv"))))
                                                              object = "projects/nabd/commercial_report/soybean/inputfiles/commercial_2023/Licensee_2023_soy.csv"))))

trait.group <- unique(data.table(s3read_using(FUN = read.csv,
                                              bucket = "bay-breeding-np-nadit-635590664227",
                                              # object = "projects/nabd/commercial_report/soybean/inputfiles/commercial_2022/Soy Head Trait Grouping.csv")))
                                              object = "projects/nabd/commercial_report/soybean/inputfiles/commercial_2023/Soy Head Trait Grouping.csv")))

sale.p.values <- unique(unique(data.table(s3read_using( FUN = read_xlsx,
                                              bucket = "bay-breeding-np-nadit-635590664227",
                                              # object = "projects/nabd/commercial_report/soybean/inputfiles/commercial_2022/2023top10_products_byregion_and _Brand_zhi.xlsx",
                                              object = "projects/nabd/commercial_report/soybean/inputfiles/commercial_2023/2023top10_products_byregion_and _Brand_zhi.xlsx",
                                              sheet = '2023 top_productsbyregion'))))
setnames(sale.p.values, c("Asgrow top 10", "Channel top 10", "Regional top 10"), c("Asgrowtop10", "Channeltop10", "Regionaltop10"))
top10.p <- unique(sale.p.values[!is.na(Asgrowtop10) | !is.na(Channeltop10) | !is.na(Regionaltop10), list(Region, CHECK_BRAND, CHECK_PRODUCT)])
# # no duplicated county except for Canada
# prod.segmt <- unique(s3read_using(
#   read.csv,
#   bucket = "bay-breeding-np-nadit-635590664227",
#   object = "projects/nabd/commercial_report/soybean/inputfiles/commercial_2020/product_segment_tccwarehouse.csv",
#   stringsAsFactors = F
# ))
# 
# prod.segmt <- prod.segmt %>% 
#   distinct(subcountry_name, subsubcountry_name, product_segment = product_segment_tccwarehouse) %>% 
#   mutate(
#     product_segment = gsub("NA-ProdSegmt-", "", product_segment),
#     subsubcountry_name = case_when(
#       subsubcountry_name == "LaMoure" & subcountry_name == "North Dakota" ~ "La Moure",
#       subsubcountry_name == "Fond du Lac" & subcountry_name == "Wisconsin" ~ "Fond Du Lac",
#       subsubcountry_name == "LaPorte" & subcountry_name == "Indiana" ~ "La Porte",
#       subsubcountry_name == "DeWitt" & subcountry_name == "Illinois" ~ "De Witt",
#       subsubcountry_name == "O'Brien" & subcountry_name == "Iowa" ~ "O Brien",
#       subsubcountry_name == "DeKalb" & subcountry_name == "Illinois" ~ "De Kalb",
#       subsubcountry_name == "LaSalle" & subcountry_name == "Illinois" ~ "La Salle",
#       subsubcountry_name == "Lac qui Parle" & subcountry_name == "Minnesota" ~ "Lac Qui Parle",
#       TRUE ~ subsubcountry_name
#     )
#   )
# colnames(prod.segmt) <- toupper(colnames(prod.segmt))

prod.segmt.raw <- data.table(unique(s3read_using(
  read.csv,
  bucket = "bay-breeding-np-nadit-635590664227",
  #object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2020/product_segment_tccwarehouse.csv",
  #object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2021/na_corn_soy_loc_rm_segment_2020_2021_BigQuery.csv",
  # object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2022/na_corn_soy_loc_rm_segment_2021_2022_BigQuery.csv",
  object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2023/na_corn_soy_loc_rm_segment_2021_2022_BigQuery.csv",
  stringsAsFactors = F
)))

# Soybean product segments
soy.prodsegmt <- unique(prod.segmt.raw[crop == 'Soybeans' & !is.na(product_segment), list(planting_year, country, State, County, product_segment)])

# to remove a county has two or more prodsegment assigned by different years
soy.prodsegmt[, prodsegmt_count := length(unique(product_segment)), by = c('country', 'State', 'County')]
prod.segmt <- soy.prodsegmt[prodsegmt_count == 1 | (prodsegmt_count >1 & planting_year == 2021)]

# keep single record if a county has multiple product segment
prod.segmt[, product_segment := paste0(sort(unique(product_segment)), collapse="|"), by = c('country', 'State', 'County')]
prod.segmt[,  c('planting_year', 'prodsegmt_count') := NULL]
setkey(prod.segmt, NULL)
prod.segmt <- unique(prod.segmt)
# colnames(prod.segmt) <- toupper(colnames(prod.segmt))
# setnames(prod.segmt, 'PRODUCT_SEGMENT', 'NA_ProdSegmt')


#prod.segmt <- unique(prod.segmt.raw[crop == 'Corn' & planting_year == 2021 & !is.na(product_segment), list(country, State, County, product_segment)])
setnames(prod.segmt, c('State', 'County'), c('subcountry_name', 'subsubcountry_name'))
prod.segmt <- prod.segmt %>% 
  distinct(subcountry_name, subsubcountry_name, product_segment) %>% 
  mutate(
    subsubcountry_name = case_when(
      subsubcountry_name == "LaMoure" & subcountry_name == "North Dakota" ~ "La Moure",
      subsubcountry_name == "Fond du Lac" & subcountry_name == "Wisconsin" ~ "Fond Du Lac",
      subsubcountry_name == "LaPorte" & subcountry_name == "Indiana" ~ "La Porte",
      subsubcountry_name == "DeWitt" & subcountry_name == "Illinois" ~ "De Witt",
      subsubcountry_name == "O'Brien" & subcountry_name == "Iowa" ~ "O Brien",
      subsubcountry_name == "DeKalb" & subcountry_name == "Illinois" ~ "De Kalb",
      subsubcountry_name == "LaSalle" & subcountry_name == "Illinois" ~ "La Salle",
      subsubcountry_name == "Lac qui Parle" & subcountry_name == "Minnesota" ~ "Lac Qui Parle",
      T ~ subsubcountry_name
    )
  )

colnames(prod.segmt) <- toupper(colnames(prod.segmt))
setnames(prod.segmt, 'PRODUCT_SEGMENT', 'NA_ProdSegmt')


# have some duplicated county
# prod.segmt.api <- unique(s3read_using(
#   read.csv,
#   bucket = "bay-breeding-np-nadit-635590664227",
#   object = "projects/nabd/commercial_report/soybean/inputfiles/commercial_2020/product_segment_api.csv",
#   stringsAsFactors = F
# ))
# 
# prod.segmt.api <- prod.segmt.api %>% 
#   distinct(subcountry_name, subsubcountry_name, product_segment_api)
# 
# colnames(prod.segmt.api) <- toupper(colnames(prod.segmt.api))

# with duplicated State and county
# loc.rm.api <- unique(s3read_using(read.csv,
#                                   bucket = "bay-breeding-np-nadit-635590664227",
#                                   object = "projects/nabd/commercial_report/soybean/inputfiles/commercial_2020/location_rm_api.csv",
#                                   stringsAsFactors = F
# ))
# 
# loc.rm.api <- loc.rm.api %>% 
#   distinct(subcountry_name, subsubcountry_name, location_rm_api)
# 
# colnames(loc.rm.api) <- toupper(colnames(loc.rm.api))


prod.age <- unique(data.table(s3read_using(FUN = read.csv,
                                           bucket = "bay-breeding-np-nadit-635590664227",
                                           # object = "projects/nabd/commercial_report/soybean/inputfiles/commercial_2022/2022_US_SOYBEANS_AGE.csv")))
                                           object = "projects/nabd/commercial_report/soybean/inputfiles/commercial_2023/2023_US_SOYBEANS_AGE.csv")))

prod.age <- prod.age[!is.na(PROJECTED_AGE)]
prod.age <- prod.age %>% 
  select(PRODUCT_NAME, PROJECTED_AGE) %>% 
  distinct()

setnames(prod.age, c("PRODUCT_NAME"), c("PRODUCT_NAME_H"))


head.brands <- head.comp.brand.lst %>%  filter(Brand_Company =='BAYER') %>% select(-Brand_Company)
setnames(head.brands, c('BRAND', 'Brand_Group'), c('BRAND_NAME_H', 'BRAND_GROUP_H'))

comp.brands <- head.comp.brand.lst %>%  filter(Brand_Company =='Competitor') %>% select(-Brand_Company)
setnames(comp.brands, c('BRAND', 'Brand_Group'), c('BRAND_NAME_C', 'BRAND_GROUP_C'))

head.trait <- copy(trait.group)
setnames(head.trait, c('HEAD_TRAIT', 'HEAD_Grouping'), c('CM_TRAIT_H', 'CM_Trait_Group_H'))
comp.trait <- copy(trait.group)
setnames(comp.trait, c('HEAD_TRAIT', 'HEAD_Grouping'), c('CM_TRAIT_C', 'CM_Trait_Group_C'))
setnames(td.data, c("Crop.Name.SHH",                    
                    "Season.Name.SHH",                 
                    "Sub.Country.Name..State.Name.",
                    "Sub.Sub.Country.Name..County.Name.",
                    "Field.Location",
                    "Seed.Region.Name",
                    "Harvest.Type.SHH",
                    "Is.Irrigated.SHH",
                    "Test.Set.Stage.Name.SHH",
                    "Previous.Crop.Name.SHH",
                    "Field.Planting.Date.SHH",
                    "Test.Set.Name.SHH",
                    "Field.Name.SHH",
                    "Rep.Is.Relinquished.SHH",          
                    "Entry.Number..Check.",
                    "Seed.Brand.Name..Check.",          
                    "Seed.Product.Name..Check.",
                    "Seed.Trait.Name..Check.",
                    "Maturity.Rating..Check.",
                    "Obs.Rating..Check...English.",
                    "Entry.Number..Other.",
                    "Seed.Brand.Name..Other.",
                    "Seed.Product.Name..Other." ,
                    "Seed.Trait.Name..Other.",
                    "Maturity.Rating..Other.",
                    "Obs.Rating..Other...English."),
         
         c("CROP_NAME",                     
           "SEASON_YEAR",                   
           "SUBCOUNTRY_NAME" ,    
           "SUBSUBCOUNTRY_NAME",
           "BR_LOCN_NAME" ,                   
           #"BR_LOCN_REF_ID"  ,             
           "REGION_NAME" ,                
           "HARVEST_TYPE_NAME",                  
           "IS_IRRIGATED" ,                 
           "TEST_SET_STAGE",           
           "PREVIOUS_CROP_NAME" ,           
           "PLANTING_DATE" ,          
           "TEST_SET_NAME",                 
           "BR_FIELD_NAME",                    
           "REP_IS_RELINQUISHED" ,          
           #"REP_IS_ABANDONED",                  
           #"REP_IS_FINAL" ,                     
           "ENTRY_NUM_H" ,             
           "BRAND_NAME_H" ,          
           "PRODUCT_NAME_H" ,        
           "CM_TRAIT_H" ,          
           "CM_RM_H" ,          
           "YIELD_H",      
           "ENTRY_NUM_C",              
           "BRAND_NAME_C" ,          
           "PRODUCT_NAME_C" ,        
           "CM_TRAIT_C",           
           "CM_RM_C" ,          
           "YIELD_C"))
td.data <- td.data[!is.na(YIELD_H)&!is.na(YIELD_C)]

# setnames(td.data, c("Seed.Brand.Name..Check.", "Seed.Brand.Name..Other."), c("BRAND_NAME_H", "BRAND_NAME_C"))
# brand <- unique(td.data[, list(BRAND_NAME_H, BRAND_NAME_C)])
# h.b <- unique(brand[, list(BRAND_NAME_H)])
# h.c <- unique(brand[, list(BRAND_NAME_C)])
# setnames(h.b, "BRAND_NAME_H", "BRAND_NAME")
# setnames(h.c, "BRAND_NAME_C", "BRAND_NAME")
# h.b[, Is_Competitor := "FALSE"]
# h.c[, Is_Competitor := "TRUE"]
# b.hc <- rbind(h.b, h.c)
# write.csv(b.hc, 'Soy_Brands_List.csv')


# merge data
h2h.h <- merge(td.data, head.brands, by = "BRAND_NAME_H")
h2h.hc <- merge(h2h.h, comp.brands, by = "BRAND_NAME_C")

h2h.hc.trait1 <- merge(h2h.hc, head.trait, by = 'CM_TRAIT_H', all.x = TRUE)
h2h.hc.trait2 <- merge(h2h.hc.trait1, comp.trait, by = 'CM_TRAIT_C', all.x = TRUE)

h2h.hc.trait2$CM_Trait_Group_H <- as.character(h2h.hc.trait2$CM_Trait_Group_H)
h2h.hc.trait2$CM_Trait_Group_C <- as.character(h2h.hc.trait2$CM_Trait_Group_C)
h2h.hc.trait2[, CM_Trait_Group_H := ifelse(is.na(CM_Trait_Group_H) | CM_Trait_Group_H == 'NA', 'N/A', h2h.hc.trait2$CM_Trait_Group_H)]
h2h.hc.trait2[, CM_Trait_Group_C:= ifelse(is.na(CM_Trait_Group_C) | CM_Trait_Group_C == 'NA', 'N/A', CM_Trait_Group_C)]

# compute RM and trait value difference between head and comparison
h2h.hc.trait2[, c("RM_Diff", "Yield_Diff") := list((CM_RM_C - CM_RM_H), (YIELD_H - YIELD_C))]

# keep any records with RM difference: -0.2 and 0.2
h2h.final <- h2h.hc.trait2[round(abs(RM_Diff), 2) <= 0.2]
h2h.final$PRODUCT_NAME_H <- as.character(h2h.final$PRODUCT_NAME_H)
h2h.final$PRODUCT_NAME_C <- as.character(h2h.final$PRODUCT_NAME_C)
# to remove duplicate records
h2h.final <- h2h.final[PRODUCT_NAME_H != PRODUCT_NAME_C]
#h2h.final <- h2h.final %>% filter(PRODUCT_NAME_H != PRODUCT_NAME_C) 
h2h.final <- h2h.final %>% mutate( Win_Lose = ifelse(Yield_Diff > 0, 1, 0)) %>% 
  mutate(Yld_Diff_Less15_flag := ifelse(abs(Yield_Diff) <= 15, T, F)) %>%
  #  mutate(CM_Trait_Matched_Flag := ifelse(CM_Trait_Group_H == CM_Trait_Group_C, 'T', 'F')) %>% 
  mutate(Prod_RM_Group = as.character(cut(CM_RM_H, breaks=c(-1.0, -0.1, 0.9, 1.9, 2.9, 3.9, 4.9, 5.9, 6.9, 8.9),
                                          labels = c('00', '0', '1', '2', '3', '4', '5', '6', '7+'),
                                          include.lowest=TRUE, right = TRUE)))
h2h.final <- as.data.table(h2h.final)
h2h.final[,Prod_RM_Group := paste0("'",Prod_RM_Group)]
#h2h.final[, Win_Lose := ifelse(Yield_Diff > 0, 1, 0)]

#h2h.final[, Yld_Diff_Less15_flag := ifelse(abs(Yield_Diff) <= 15, 'T', 'F')]

h2h.final[, CM_Trait_Matched_Flag := ifelse((CM_Trait_Group_H == CM_Trait_Group_C | (CM_Trait_Group_H == "XF" & CM_Trait_Group_C %in% c("ENLIST", "LL", "RR2X"))), T, F)]

#h2h.final[, Prod_RM_Group := as.character(cut(CM_RM_H, breaks=c(-1.0, -0.1, 0.9, 1.9, 2.9, 3.9, 4.9, 5.9, 6.9, 8.9),
#                                              labels = c('00', '0', '1', '2', '3', '4', '5', '6', '7+'),
#                                             include.lowest=TRUE, right = TRUE))]

h2h.final <- merge(h2h.final, prod.age, by = 'PRODUCT_NAME_H', all.x = TRUE)
# remove duplicate records
setkey(h2h.final, NULL)
h2h.final <- unique(h2h.final)

# t1 <- h2h.final[PRODUCT_NAME_H == '3823RXF']
# t1[, Top10_Flag := NULL]
# t1 <- merge(t1, top10.p, by = c('REGION_NAME', 'BRAND_NAME_H', 'PRODUCT_NAME_H'), all.x = TRUE)


# merge with top10 product list by sale region
top10.p[, Top10_Flag := 'TRUE']
setnames(top10.p, c("Region", "CHECK_BRAND", "CHECK_PRODUCT"), c('REGION_NAME', 'BRAND_NAME_H', 'PRODUCT_NAME_H'))
top10.p[, BRAND_NAME_H := toupper(BRAND_NAME_H)]
h2h.final <- merge(h2h.final, top10.p, by = c('REGION_NAME', 'BRAND_NAME_H', 'PRODUCT_NAME_H'), all.x = TRUE)

#write.csv(h2h.final, "TD_2019_Soy_H2H_Report_09_13_19.csv", na ="", row.names = FALSE)
# s3write_using(h2h.final, FUN = write.csv, bucket = "bay-breeding-np-nadit-635590664227",
#               object = "projects/nabd/commercial_report/TD_2019_Soy_Product_Performance_H2H_Report.csv",row.names= FALSE)
outfile = paste0("TD_2023_Soy_H2H_Report_",format(Sys.Date(),format = "%b_%d_%Y"), "_", this_week,".csv")
s3write_using(h2h.final, FUN = write.csv, bucket = "bay-breeding-np-nadit-635590664227",
              # object = paste0("projects/nabd/commercial_report/soybean/soy_H2H_2022_weeklydata/",outfile),row.names= FALSE)
              object = paste0("projects/nabd/commercial_report/soybean/soy_H2H_2023_weeklydata/",outfile),row.names= FALSE)
#write.csv(h2h.final, 'soy_commercial_h2h_final_1_3_2022.csv', row.names = FALSE)

# add product segment
h2h.final.prodsegmt <- h2h.final %>% 
  left_join(prod.segmt, by = c("SUBCOUNTRY_NAME", "SUBSUBCOUNTRY_NAME")) %>% 
  # left_join(prod.segmt.api, by = c("SUBCOUNTRY_NAME", "SUBSUBCOUNTRY_NAME")) %>% 
  # mutate(PRODUCT_SEGMENT = if_else(is.na(PRODUCT_SEGMENT) & !is.na(PRODUCT_SEGMENT_API),
  #                                  PRODUCT_SEGMENT_API,
  #                                  PRODUCT_SEGMENT)) %>% 
  # select(-PRODUCT_SEGMENT_API) %>% 
  distinct()


h2h.previous.year <- unique(s3read_using(
  read.csv,
  object = "projects/nabd/commercial_report/soybean/soy_H2H_2021_weeklydata/TD_2021_Soy_H2H_Report_Age_Jan_10_2022_wkFinl.csv",
  bucket = "bay-breeding-np-nadit-635590664227",
  stringsAsFactors = F
))

# h2h.previous.year.transform <- h2h.previous.year %>% 
#   rename(PROJECTED_AGE = Age_in_2020)

h2h.two.years <- h2h.final.prodsegmt %>% 
  bind_rows(h2h.previous.year)
# add location rm
# h2h.final.prodsegmt.locRM <- h2h.final.prodsegmt %>% 
#   #left_join(loc.rm, by = c("SUBCOUNTRY_NAME", "SUBSUBCOUNTRY_NAME")) %>% 
#   left_join(loc.rm.api, by = c("SUBCOUNTRY_NAME", "SUBSUBCOUNTRY_NAME")) %>% 
#   # mutate(LOCATION_RM = if_else(is.na(LOCATION_RM) & !is.na(LOCATION_RM_API),
#   #                              LOCATION_RM_API,
#   #                              LOCATION_RM)) %>% 
#   # select(-LOCATION_RM_API) %>% 
#   rename(LOCATION_RM = LOCATION_RM_API) %>% 
#   distinct()

s3write_using(h2h.two.years, FUN = write.csv, bucket = "bay-breeding-np-nadit-635590664227",
              object = "projects/nabd/commercial_report/soybean/soy_H2H_2022_weeklydata/TD_2022_Soy_H2H_Report_Spotfie.csv",
              row.names= FALSE)
