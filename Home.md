#install.packages("data.table")
library(data.table) 
#install.packages("bit64")           
library(bit64)
#install.packages("aws.s3")
library(aws.s3)
library(tidyverse)
library(readxl)
# disable sicentific notation
options(scipen=999) 
####################################################################################
# read in product list for H2H
#prod.lst <- data.table(s3read_using( FUN = read.csv,
#                                     bucket = "bay-breeding-np-nadit-635590664227",
#                                     object = "projects/nabd/commercial_report/corn_H2H_inputfiles/breeding/corn_2018_P4_CM_Product_List_formated.csv"))

# get unique product list and format in a string seperate with comma
# so that the list can be passed to SQL query dynamically
#p.lst <- paste("'",as.character(prod.lst$PRODUCT),"'",collapse=", ",sep="")
####################################################################################
# note: the data is updated in the breeding plot data retrival R code ("get_NA_corn_plot_data_prodsegmnt_rm_CSW.R") in 2021
rs_em.data <- data.table(s3read_using(FUN = read.csv,
                                      bucket = "bay-breeding-np-nadit-635590664227",
                                      #object = "projects/nabd/commercial_report/entry_mean_data/na_all_crops_r_p1_cm_entry_mean_2020.csv",
                                      #object = "projects/nabd/commercial_report/entry_mean_data/na_corn_r_p3_p4_cm_plot_mean_2021.csv",
                                      object = "projects/nabd/commercial_report/entry_mean_data/na_corn_r_p4_cm_plot_mean_2022.csv",
                                      stringsAsFactors = FALSE))

colnames(rs_em.data) <- toupper(colnames(rs_em.data))


p4.cm.data <- rs_em.data %>% 
  filter(CROP == "Corn") %>% 
  filter(EXPER_TYPE_NAME ==  'Research') %>% 
  filter(EXPERIMENT_STAGE_REF_ID %in% c('CM','P4')) %>% 
  filter(OBSRVTN_REF_CD %in% c('YLD_BE', 'MST_BE'))

p4.cm.data.yld <- p4.cm.data %>% 
  filter(OBSRVTN_REF_CD == "YLD_BE")

# note: the pedigree name of product list was updated based on product360 in the "validate_rib_non_rib_breeding_products.R' code
prod.pedi <- data.table(s3read_using( FUN = read.csv,
                                      bucket = "bay-breeding-np-nadit-635590664227",
                                      # object = "projects/nabd/commercial_report/corn/inputfiles/breeding_2020/corn H2H List_Final-Breeding-V02.csv", 
                                      #object = "projects/nabd/commercial_report/corn/inputfiles/breeding_2021/NA_Corn_Pedi_Product_List.csv",
                                      object = "projects/nabd/commercial_report/corn/inputfiles/breeding_2022/NA_Corn_Pedi_Product_List.csv",
                                      stringsAsFactors = F))

# spray.fields <- data.table(s3read_using(read_xlsx,
#                                      object = "projects/nabd/commercial_report/corn/inputfiles/breeding_2021/FieldObservationData.xlsx",
#                                      bucket = "bay-breeding-np-nadit-635590664227",
# ))
# 
# spray.fields <- unique(spray.fields[OBSRVTN_NAME =="Pesticide  type  (Includes Herb, Insect, and Fungi)" & OBSRVTN_VALUE =="Fungicide", list (BR_FIELD_ID, FIELD_NAME)])
# 
tarspot.df <- data.table(s3read_using(FUN = read.csv,
                                        object = "projects/nabd/commercial_report/corn/inputfiles/breeding_2022/2022_Rep_Status_Report_05-02-TS-Network-Characterization.csv",
                                        bucket = "bay-breeding-np-nadit-635590664227",
))
tarspot.df <- unique(tarspot.df[, list(BR_FIELD_ID , Final_Classification)])
setnames(tarspot.df, c("BR_FIELD_ID", "Final_Classification"), c("FIELD_ID", "TarSpot_Serverity"))

# tt=prod.pedi[PEDIGREE_NAME %in% c('JEDA415-DDF-T1C1+HINI403-MTH-T1A2^GADO815-HTT-T1B1+HINI403', 'JEDA415-DDF-T1C1+HINI403-MTH-T1A2')]
# tt1=prod.pedi[PRODUCT_NAME_Alias =='DKC69-99']

#setnames(prod.pedi, "pedigree_name", "PEDIGREE_NAME")                                  
# prod.pedi <- prod.pedi %>% 
#   select(PEDIGREE_NAME, PRODUCT_NAME, CM_RM, Brand, BRAND, CM_Trait, Product_Stage, PRODUCT_NAME_Alias) %>% 
#   mutate(
#     Product_Stage = if_else(
#       Product_Stage == "ND_2020",
#       "ND",
#       Product_Stage
#     )
#   ) %>% 
#     distinct()

#write.csv(prod.pedi, 'NA_Corn_Pedi_Prod_2020.csv')
# note: the data is updated in the breeding plot data retrival R code (commercial_report_soybean_2021 project and "get_R_P3_P4_CM_Plot_Data_CSW.R") in 2021
# unique county
prod.segmt.raw <- data.table(s3read_using(FUN = read.csv,
                                      bucket = "bay-breeding-np-nadit-635590664227",
                                      object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2022/na_corn_soy_loc_rm_segment_2021_2022_BigQuery.csv",
                                      stringsAsFactors = FALSE))
# corn product segments
corn.prodsegmt <- unique(prod.segmt.raw[crop == 'Corn' & !is.na(product_segment), list(planting_year, country, State, County, product_segment)])

# to remove a county has two or more prodsegment assigned by different years
corn.prodsegmt[, prodsegmt_count := length(unique(product_segment)), by = c('country', 'State', 'County')]
prod.segmt <- corn.prodsegmt[prodsegmt_count == 1 | (prodsegmt_count >1 & planting_year == 2022)]

# keep single record if a county has multiple product segment
prod.segmt[, product_segment := paste0(sort(unique(product_segment)), collapse="|"), by = c('country', 'State', 'County')]
prod.segmt[,  c('planting_year', 'prodsegmt_count') := NULL]
setkey(prod.segmt, NULL)
prod.segmt <- unique(prod.segmt)
colnames(prod.segmt) <- toupper(colnames(prod.segmt))
setnames(prod.segmt, 'PRODUCT_SEGMENT', 'NA_ProdSegmt')

# prod.segmt <- prod.segmt.raw %>% 
#   rename(
#     NA_ProdSegmt = product_segment_tccwarehouse,
#     COUNTRY = country_name,
#     STATE = subcountry_name,
#     COUNTY = subsubcountry_name
#   ) %>% 
#   mutate(
#     NA_ProdSegmt = gsub("NA-ProdSegmt-", "", NA_ProdSegmt, fixed = T)
#   ) %>% 
#   distinct()

# prod.segmt.api.raw <- s3read_using(
#   read.csv,
#   bucket = "bay-breeding-np-nadit-635590664227",
#   object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2020/product_segment_api.csv"
# )
# 
# prod.segmt.api <- prod.segmt.api.raw %>% 
#   rename(
#     NA_ProdSegmt_API = product_segment_api,
#     COUNTRY = country_name,
#     STATE = subcountry_name,
#     COUNTY = subsubcountry_name
#   ) %>% 
#   distinct()


# loc.rm.raw <- data.table(s3read_using( FUN = read.csv,
#                                    bucket = "bay-breeding-np-nadit-635590664227",
#                                    object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2020/location_rm_tccwarehouse.csv",
#                                    stringsAsFactors = F))

loc.rm.corn <- unique(prod.segmt.raw[crop == 'Corn' & !is.na(location_rm), list(planting_year, country, State, County, location_rm)])

# to remove a county has two or more prodsegment assigned by different years
loc.rm.corn[, loc_rm_count := length(unique(location_rm)), by = c('country', 'State', 'County')]
loc.rm.2022.corn <- loc.rm.corn[loc_rm_count == 1 | (loc_rm_count >1 & planting_year == 2022)]

# keep single record if a county has multiple product segment
loc.rm.2022.corn[,  c('planting_year', 'loc_rm_count') := NULL]
# remove duplicte RM record in same county
loc.rm.2022.corn[, loc_RM := min(location_rm), by = c('country', 'State', 'County')]
loc.rm <- unique(loc.rm.2022.corn[, list(country, State, County, loc_RM) ])
colnames(loc.rm) <- toupper(colnames(loc.rm))
# loc.rm <- loc.rm.raw %>% 
#   rename(
#     USER_DEF_REGION_NAME = location_rm_tccwarehouse,
#     COUNTRY = country_name,
#     STATE = subcountry_name,
#     COUNTY = subsubcountry_name
#   ) %>% 
#   mutate(
#     loc_RM = gsub("RM-", "", USER_DEF_REGION_NAME),
#     COUNTY = case_when(
#       (COUNTY == "Mclennan" & STATE == "Texas") ~ "McLennan",
#       T ~ COUNTY
#     )
#   ) %>% 
#   select(-USER_DEF_REGION_NAME) %>% 
#   distinct()

# actual.rm.api.raw <- unique(s3read_using(read.csv,
#                                      bucket = "bay-breeding-np-nadit-635590664227",
#                                      object = "projects/nabd/commercial_report/corn/inputfiles/breeding_2020/actual_rm_api.csv",
#                                      stringsAsFactors = F
# ))

actual.rm <- unique(prod.segmt.raw[crop == 'Corn' & planting_year == 2022 & !is.na(actual_rm), list(field_id, actual_rm)])
setnames(actual.rm, c("field_id", "actual_rm"), c("MIDAS_FIELD_ID", "ACTUAL_RM"))
# actual.rm.api <- actual.rm.api.raw %>% 
#   rename(COUNTRY = country_name, STATE = subcountry_name, COUNTY = subsubcountry_name) %>% 
#   distinct(field_id, actual_rm)
# colnames(actual.rm.api) <- toupper(colnames(actual.rm.api))

# loc.rm.api.raw <- s3read_using( FUN = read.csv,
#                                 bucket = "bay-breeding-np-nadit-635590664227",
#                                 object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2020/location_rm_api.csv")
# 
# loc.rm.api <- loc.rm.api.raw %>% 
#   rename(
#     loc_RM_API = location_rm_api,
#     COUNTRY = country_name,
#     STATE = subcountry_name,
#     COUNTY = subsubcountry_name
#   ) %>% 
#   distinct()


# loc.rm[duplicated(loc.rm[, list(COUNTY, STATE, COUNTRY)]) | duplicated(loc.rm[, list(COUNTY, STATE, COUNTRY)], fromLast = T)]
# merge product list and prod and pedigree mapping file

#p.list <- merge(prod.lst, prod.pedi, by ='PRODUCT_NAME')
# remove bad brand name
#p.list <- p.list[!BRAND =='3 STAR LETTUCE']
# read in environmental stress data
###################################################################################################################################################
# stress <- data.table(s3read_using(read.csv,
#                                   object = "projects/nabd/commercial_report/corn/inputfiles/breeding_2022/na_2022_corn_brd_field_es.csv",
#                                   bucket = "bay-breeding-np-nadit-635590664227"))
# stress.2022 <- unique(stress[year == 2022, list(field_id, vegetative_drought_stress_level, flowering_drought_stress_level, grainfill_drought_stress_level, overall_drought_stress_level, 
#                                                 overall_heat_stress_level, comb_stress_score_cat, field_weather_scenario, field_soil_scenario, field_env_scenario)])
# setnames(stress.2021, 'field_id', "FIELD_ID")
# stress.2021[, BR_FIELD_ID := as.character(BR_FIELD_ID)]
# trait.mean.data <- merge(trait.mean.data, stress.2021, by = "BR_FIELD_ID", all.x = TRUE)
##################################################################################################################################################

# merge data
em.good <- data.table(merge(p4.cm.data.yld, prod.pedi, by = "PEDIGREE_NAME"))

# QC data
#em.good <- em.data[(OBSRVTN_REF_CD == 'YLD_BE' &  ENTRY_MEAN >20 & ENTRY_MEAN < 400)]
#setnames(em.good, c('TEST_SET_SEASON', 'EXPERIMENT_STAGE_REF_ID'), c('SEASON', 'EXPER_STAGE_REF_ID'))
setnames(em.good,  c('PLANTING_YEAR', 'EXPERIMENT_STAGE_REF_ID'),  c('Year', 'EXPER_STAGE_REF_ID'))

# compute mean data by CM_Name_Alias and field
#em.good[, Year := substr(SEASON, 1, 4)]

# head and comparison
head <- unique(em.good[Brand %in% c("CH", "DK"),
                       list(Year, EXPER_STAGE_REF_ID, PRODUCT_NAME_Alias, Brand, BRAND, Product_Stage, RMG, CM_RM, CM_Trait, CM_TRAIT, MIDAS_FIELD_ID, FIELD_LONGITUDE, FIELD_LATITUDE, FIELD_NAME, FIELD_LOC, 
                            COUNTY, STATE, COUNTRY, ENTRY_MEAN)])

comparison <- unique(em.good[Brand %in% c("CP"), 
                             list(Year, MIDAS_FIELD_ID, PRODUCT_NAME_Alias, Brand, BRAND, Product_Stage, CM_RM, CM_Trait,CM_TRAIT,
                                  ENTRY_MEAN)])



# setnames(head, c('PRODUCT_NAME_Alias', 'Brand', 'BRAND', 'Product_Stage', 'CM_RM', 'CM_Trait', 'ENTRY_MEAN', 'TEST_SET_ENTRY_ID'), 
#          c('Product_H', 'Brand_Abbrev_H', 'BRAND_H', 'Product_Stage_H', 'CM_RM_H', 'CM_Trait_H', 'Yield_H', "TEST_SET_ENTRY_ID_H"))
# setnames(comparison, c('PRODUCT_NAME_Alias', 'Brand', 'BRAND', 'Product_Stage', 'CM_RM', 'CM_Trait', 'ENTRY_MEAN', "TEST_SET_ENTRY_ID"), 
#          c('Product_C', 'Brand_Abbrev_C', 'BRAND_C', 'Product_Stage_C', 'CM_RM_C', 'CM_Trait_C', 'Yield_C', "TEST_SET_ENTRY_ID_C"))

setnames(head, c('PRODUCT_NAME_Alias', 'RMG', 'Brand', 'BRAND', 'Product_Stage', 'CM_RM', 'CM_Trait', 'CM_TRAIT', 'ENTRY_MEAN'), 
         c('Product_H', 'Prod_RM_Group', 'Brand_Abbrev_H', 'BRAND_H', 'Product_Stage_H', 'CM_RM_H', 'CM_Trait_H', 'CM_TRAIT_H', 'Yield_H'))
setnames(comparison, c('PRODUCT_NAME_Alias', 'Brand', 'BRAND', 'Product_Stage', 'CM_RM', 'CM_Trait', 'CM_TRAIT', 'ENTRY_MEAN'), 
         c('Product_C', 'Brand_Abbrev_C', 'BRAND_C', 'Product_Stage_C', 'CM_RM_C', 'CM_Trait_C', 'CM_TRAIT_C', 'Yield_C'))

# merge with loc RM data
head <- merge(head, loc.rm, by = c('COUNTY', 'STATE', 'COUNTRY'), all.x = TRUE)

# merge head and comparison
head.comp <- merge(head, comparison,  by =c("Year", "MIDAS_FIELD_ID"), allow.cartesian=TRUE)

# compute RM and trait value difference between head and comparison
head.comp[, c("RM_Diff", "Yield_Diff") := list((CM_RM_H - CM_RM_C), (Yield_H - Yield_C))]

# keep any records with RM difference: -3 and 1 (Note: CP needs 3 days shorter and 1 day longer than our test products)
#head.comp.rm <- head.comp[RM_Diff >= -1 & RM_Diff <= 3] 
# keep any records with RM difference: +/- 2 to align with commercical report. the change is done in 2021
head.comp.rm <- head.comp[RM_Diff >= -2 & RM_Diff <= 2] 

# to remove duplicate records
head.comp.rm$Product_H <- as.character(head.comp.rm$Product_H)
head.comp.rm$Product_C <- as.character(head.comp.rm$Product_C)
h2h.final <- head.comp.rm[Product_H != Product_C]

#
h2h.final[, Yld_Diff_75_flag := ifelse(abs(Yield_Diff) <= 75, 'T', 'F')]

# > unique(h2h.final$CM_Trait_H)
# [1] "SS" "VT"
# > unique(h2h.final$CM_Trait_C)
# [1] "VT" "SS"

h2h.final[, CM_Trait_Matched_Flag := ifelse(CM_Trait_H == CM_Trait_C, 'T', 'F')]

#head.comp[, BR_FIELD_ID := NULL]
# h2h.final[, Prod_RM_Group := as.character(cut(CM_RM_H, breaks=c(60, 72, 77, 82, 87, 92, 97, 102, 107, 112, 117, 122, 127, 132),
#                                               labels = c(70, 75, 80, 85, 90, 95, 100, 105, 110, 115, 120, 125, 130),
#                                               include.lowest=TRUE, right = TRUE))]

h2h.final[, Loc_RM_Flag := ifelse(abs(as.numeric(Prod_RM_Group) - as.numeric(LOC_RM)) <= 5, 'T', 'F')]

h2h.final[, Loc_Field := paste0(FIELD_LOC, ":", FIELD_NAME)]
# head.comp.rm5[, RM_Range := ifelse(Pipeline %in% c(70, 75, 80, 85, 90), 'RM70_90',
#                                    ifelse(Pipeline %in% c(95, 100, 105), 'RM95_105',
#                                           ifelse(Pipeline %in% c(110, 115, 120), 'RM110_120', NA)))]
#head.comp[, BR_FIELD_ID := NULL]
h2h.final<- merge(h2h.final,prod.segmt,  by =c("COUNTRY","STATE","COUNTY"), all.x =TRUE)

h2h.match.df <- h2h.final[Yld_Diff_75_flag == 'T' &
                            CM_Trait_Matched_Flag == 'T' &
                            Loc_RM_Flag == 'T']
h2h.match.df[, loc_count := length(unique(MIDAS_FIELD_ID)), by = c('Prod_RM_Group', 'Product_H', 'Product_C')]
h2h.match.df[, max_rm_group_loc_count := max(loc_count), by = 'Prod_RM_Group']
h2h.match.df[, loc_count_flag := ifelse((max_rm_group_loc_count >= 20 & loc_count >= 10) |
                                          max_rm_group_loc_count < 20, 'T', 'F')]


# remove any reocrd does not not meet loc count criteria
h2h.match.df.final <- h2h.match.df[loc_count_flag == 'T']
h2h.match.df.final[, c('loc_count', 'max_rm_group_loc_count') := NULL]

# t1 = h2h.final[Yld_Diff_75_flag == 'F' &
#                  CM_Trait_Matched_Flag == 'F' &
#                  Loc_RM_Flag == 'F']
# t1[, c('loc_count', 'max_rm_group_loc_count', 'loc_count_flag') := NA]
# t2=h2h.match.df[loc_count_flag == 'F']
# tt=rbind(t1, t2)
# write.csv(tt, 'data_excluded.csv')

# remove duplicate records
setkey(h2h.match.df.final, NULL)
h2h.match.df.final <- unique(h2h.match.df.final)

# add actual rm information
h2h.match.df.final <- h2h.match.df.final %>% 
  left_join(actual.rm, by = c("MIDAS_FIELD_ID"))

# include cm product age for filling product age
prod.age.h.raw <- unique(data.table(s3read_using(FUN = read.csv,
                                                 bucket = "bay-breeding-np-nadit-635590664227",            
                                                 #object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2020/2020_US_CORN_AGE.csv",
                                                 #object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2021/2021_US_CORN_AGE.csv",
                                                 object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2022/2022_US_CORN_AGE.csv",
                                                 stringsAsFactors = F)))

prod.age.h <- prod.age.h.raw[!is.na(PROJECTED_AGE)]
prod.age.h <- prod.age.h %>% 
  select(PRODUCT_NAME, PROJECTED_AGE_H = PROJECTED_AGE) %>% 
  mutate(
    Product_H = gsub("RIB","",PRODUCT_NAME),
    PROJECTED_AGE_H = as.character(PROJECTED_AGE_H)
  ) %>% 
  select(-PRODUCT_NAME) %>% 
  distinct()

# no duplicated competitor product name
prod.age.c.raw <- unique(data.table(s3read_using(FUN = read.csv,
                                                 bucket = "bay-breeding-np-nadit-635590664227",            
                                                 #object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2020/PN_Commercial_Age_2020.csv",
                                                 #object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2021/PN_Commercial_Age_2021.csv",
                                                 object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2022/PN_Commercial_Age_2022.csv",
                                                 stringsAsFactors = F)))


prod.age.c <- prod.age.c.raw %>% 
  select(Product_C = hybrid, PROJECTED_AGE_C = Product_Age_2022) %>% 
  distinct()

h2h.match.df.final2 <- h2h.match.df.final %>% 
  left_join(prod.age.h, by = c("Product_H")) %>% 
  left_join(prod.age.c, by = c("Product_C")) %>% 
  mutate(updated_date = format(Sys.time(), "%b_%d_%Y_%H_%M_%S"))

# update prodct age for newly deployed products to 0
h2h.match.df.final2[, PROJECTED_AGE_H := ifelse(Product_Stage_H == 'ND' & is.na(PROJECTED_AGE_H), '0', PROJECTED_AGE_H) ]
setnames(h2h.match.df.final2, 'MIDAS_FIELD_ID', 'FIELD_ID')

# merge with fubgicide spray dataset 
# spray.fields[, Fungicide_Sprayed := 'T']
# spray.fields[, FIELD_NAME := NULL]
# setnames(spray.fields, 'BR_FIELD_ID', 'FIELD_ID')
# h2h.match.df.final2 <- merge(h2h.match.df.final2, spray.fields, by = 'FIELD_ID', all.x = TRUE)

# # merge with TarSpot data
h2h.match.df.final2 <- merge(h2h.match.df.final2, tarspot.df, by = 'FIELD_ID', all.x = TRUE)

# # merge with stress data
# h2h.match.df.final2 <- merge(h2h.match.df.final2, stress.2021, by = 'FIELD_ID', all.x = TRUE)
###################################################### combined commercial data and breeding data
h2h.breeding <- h2h.match.df.final2 %>% 
  mutate(trial_type = "breeding",
         Yld_Diff_75_flag = case_when(
           Yld_Diff_75_flag == 'T' ~ T,
           Yld_Diff_75_flag == 'F' ~ F
         ),
         CM_Trait_Matched_Flag = case_when(
           CM_Trait_Matched_Flag == 'T' ~ T,
           CM_Trait_Matched_Flag == 'F' ~ F
         ),
         STATE = tolower(STATE),
         COUNTY = tolower(COUNTY),
         Year = as.integer(Year),
         Prod_RM_Group = as.integer(Prod_RM_Group),
         CM_Trait_Group_H = case_when(
           CM_Trait_H %in% c("SS", "Qrome") ~ "Above+Below",
           CM_Trait_H %in% c("TRE", "VT", "VT2") ~ "Above",
           T ~ CM_Trait_H
         ),
         CM_Trait_Group_C = case_when(
           CM_Trait_C %in% c("SS", "Qrome") ~ "Above+Below",
           CM_Trait_C %in% c("TRE", "VT", "VT2") ~ "Above",
           T ~ CM_Trait_C
         ),
         ) %>% 
  # select(Year, trial_type, stage = EXPER_STAGE_REF_ID, Prod_RM_Group, NA_ProdSegmt, COUNTRY, STATE, COUNTY,
  #        FIELD_NAME, ACTUAL_RM,
  #        Product_H, CM_RM_H, CM_Trait_H, CM_Trait_Group_H, BRAND_H, Yield_H, PROJECTED_AGE_H, Product_C, CM_RM_C, CM_Trait_C,
  #        CM_Trait_Group_C, BRAND_C, Yield_C,
  #        PROJECTED_AGE_C, RM_Diff,
  #        Yield_Diff, Yld_Diff_75_flag, CM_Trait_Matched_Flag, updated_date)
select(Year, trial_type, stage = EXPER_STAGE_REF_ID, Prod_RM_Group, NA_ProdSegmt, COUNTRY, STATE, COUNTY,
       FIELD_NAME, ACTUAL_RM,
       Product_H, CM_RM_H, CM_Trait_H, CM_Trait_Group_H, BRAND_H, Yield_H, PROJECTED_AGE_H, Product_C, CM_RM_C, CM_Trait_C,
       CM_Trait_Group_C, BRAND_C, Yield_C,
       PROJECTED_AGE_C, RM_Diff,
       Yield_Diff, Yld_Diff_75_flag, CM_Trait_Matched_Flag, updated_date)
       #, Fungicide_Sprayed, TarSpot_Serverity, updated_date)

# to do this need to be updated to 2022 TD H2H data
h2h.commercial.us <- s3read_using(
  read.csv,
  object = "projects/nabd/commercial_report/corn/corn_H2H_2022_weeklydata/TD_2022_Corn_H2H_Report_Spotfie.csv",
  bucket = "bay-breeding-np-nadit-635590664227"
)

# h2h.commercial.can <- s3read_using(
#   read.csv,
#   object = "projects/nabd/commercial_report/canada/corn/corn_H2H_2020_weeklydata/TD_Canada_2020_Corn_H2H_Report_Spotfire.csv",
#   bucket = "bay-breeding-np-nadit-635590664227"
# )

h2h.commercial.us.subset <- h2h.commercial.us %>% 
  mutate(trial_type = "commercial",
         COUNTRY = "United States of America",
         SUBCOUNTRY_NAME = tolower(SUBCOUNTRY_NAME),
         SUBSUBCOUNTRY_NAME = tolower(SUBSUBCOUNTRY_NAME),
         PRODUCT_NAME_Alias_C = gsub("RIB", "", PRODUCT_NAME_C, fixed = T)
         ) %>% 
  select(Year = SEASON_YEAR, trial_type, stage = TEST_SET_STAGE, Prod_RM_Group, NA_ProdSegmt = NA_ProdSegmt,
         COUNTRY, STATE = SUBCOUNTRY_NAME, COUNTY = SUBSUBCOUNTRY_NAME, FIELD_NAME = BR_FIELD_NAME, 
         ACTUAL_RM, Product_H = PRODUCT_NAME_Alias_H, CM_RM_H, CM_Trait_H = CM_TRAIT_H, CM_Trait_Group_H,
         BRAND_H = BRAND_NAME_H, Yield_H = YIELD_H, PROJECTED_AGE_H, Product_C = PRODUCT_NAME_Alias_C, CM_RM_C, CM_Trait_C = CM_TRAIT_C,
         CM_Trait_Group_C, BRAND_C = BRAND_NAME_C, Yield_C = YIELD_C,
         PROJECTED_AGE_C, RM_Diff, Yield_Diff, Yld_Diff_75_flag = Yld_Diff_Less75_flag, CM_Trait_Matched_Flag)


# h2h.commercial.can.subset <- h2h.commercial.can %>% 
#   mutate(trial_type = "commercial",
#          SUBCOUNTRY_NAME = tolower(SUBCOUNTRY_NAME),
#          SUBSUBCOUNTRY_NAME = tolower(SUBSUBCOUNTRY_NAME),
#          COUNTRY = "Canada",
#          PRODUCT_NAME_Alias_H = gsub("RIB", "", PRODUCT_NAME_H, fixed = T),
#          PRODUCT_NAME_Alias_C = gsub("RIB", "", PRODUCT_NAME_C, fixed = T)) %>% 
#   select(Year = SEASON_YEAR, trial_type, stage = TEST_SET_STAGE, Prod_RM_Group,
#          COUNTRY, STATE = SUBCOUNTRY_NAME, COUNTY = SUBSUBCOUNTRY_NAME, FIELD_NAME = BR_FIELD_NAME, 
#         Product_H = PRODUCT_NAME_Alias_H, CM_RM_H, CM_Trait_H = CM_TRAIT_H,CM_Trait_Group_H,
#          BRAND_H = BRAND_NAME_H, Yield_H = YIELD_H, Product_C = PRODUCT_NAME_Alias_C, CM_RM_C, CM_Trait_C = CM_TRAIT_C, CM_Trait_Group_C, BRAND_C = BRAND_NAME_C, Yield_C = YIELD_C,
#           RM_Diff, Yield_Diff, Yld_Diff_75_flag = Yld_Diff_Less75_flag, CM_Trait_Matched_Flag)

# h2h.breeding.commercial <- h2h.breeding %>% 
#   bind_rows(h2h.commercial.us.subset) %>% 
#   bind_rows(h2h.commercial.can.subset)
# merge with sale zone data
#h2h.final <- merge(h2h.final, sale.zone, by = c("COUNTY", "STATE", "COUNTRY"), all.x = TRUE)

# to write data to 2020 folder so that do not need to udate spotfire
s3write_using(h2h.commercial.us.subset,FUN = write.csv, bucket = "bay-breeding-np-nadit-635590664227",
             object = "projects/nabd/commercial_report/corn/BR_TD_Corn_H2H_2020_Combined.csv",row.names= FALSE)
           # object = "projects/nabd/commercial_report/corn/BR_TD_Corn_H2H_2021_Combined.csv",row.names= FALSE)

s3write_using(h2h.match.df.final2,FUN = write.csv, bucket = "bay-breeding-np-nadit-635590664227",
              #object = "projects/nabd/commercial_report/NA_Corn_P4_CM_ByField_H2H_Daily_2020.csv",row.names= FALSE)
            #object = "projects/nabd/commercial_report/NA_Corn_P4_CM_ByField_H2H_Daily_2021.csv",row.names= FALSE)
object = "projects/nabd/commercial_report/NA_Corn_P4_CM_ByField_H2H_Daily_2022.csv",row.names= FALSE)

s3write_using(h2h.match.df.final2,FUN = write.csv, bucket = "bay-breeding-np-nadit-635590664227",
              #object = paste0("projects/nabd/commercial_report/corn/corn_H2H_2021_breeding_data/NA_Corn_P4_CM_ByField_H2H_Daily_2021_", format(Sys.Date(),format = "%b_%d_%Y"),".csv"),row.names= FALSE)
          #object = paste0("projects/nabd/commercial_report/corn/corn_H2H_2021_breeding_data/NA_Corn_P4_CM_ByField_H2H_Daily_2021_", format(Sys.Date(),format = "%b_%d_%Y"),".csv"),row.names= FALSE)
object = paste0("projects/nabd/commercial_report/corn/corn_H2H_2022_breeding_data/NA_Corn_P4_CM_ByField_H2H_Daily_2022_", format(Sys.Date(),format = "%b_%d_%Y"),".csv"),row.names= FALSE)


###############################################################################################################################
##### combine moisture data back to yield data
p4.cm.data.mst <- p4.cm.data %>% 
  filter(CROP == "Corn") %>% 
  filter(EXPERIMENT_STAGE_REF_ID %in% c('CM','P4')) %>% 
  filter(OBSRVTN_REF_CD %in% c('YLD_BE', 'MST_BE')) %>% 
  group_by(MIDAS_FIELD_ID, PEDIGREE_NAME) %>% 
  #group_by(BR_FIELD_ID, TEST_SET_ENTRY_ID) %>% 
  mutate(n = length(unique(OBSRVTN_REF_CD))) %>% 
  filter(n == 2) %>% 
  select(-n) %>% 
  filter(OBSRVTN_REF_CD == "MST_BE")

# merge data
em.good <- data.table(merge(p4.cm.data.mst, prod.pedi, by = "PEDIGREE_NAME"))

# QC data
#em.good <- em.data[(OBSRVTN_REF_CD == 'YLD_BE' &  ENTRY_MEAN >20 & ENTRY_MEAN < 400)]
#setnames(em.good, c('TEST_SET_SEASON', 'EXPERIMENT_STAGE_REF_ID'), c('SEASON', 'EXPER_STAGE_REF_ID'))
setnames(em.good, 'EXPERIMENT_STAGE_REF_ID', 'EXPER_STAGE_REF_ID')

# compute mean data by CM_Name_Alias and field
em.good[, SEASON := '2022:04']
em.good[, Year := substr(SEASON, 1, 4)]

# head and comparison
head <- unique(em.good[Brand %in% c("CH", "DK"),
                       list(Year, SEASON, EXPER_STAGE_REF_ID, PRODUCT_NAME_Alias, Brand, BRAND, Product_Stage, RMG, CM_RM, CM_Trait, MIDAS_FIELD_ID, FIELD_LONGITUDE, FIELD_LATITUDE, FIELD_NAME, FIELD_LOC, 
                            COUNTY, STATE, COUNTRY,  ENTRY_MEAN)])

comparison <- unique(em.good[Brand %in% c("CP"), 
                             list(Year, MIDAS_FIELD_ID, PRODUCT_NAME_Alias, Brand, BRAND, Product_Stage, CM_RM, CM_Trait,
                                   ENTRY_MEAN)])



setnames(head, c('PRODUCT_NAME_Alias', 'Brand', 'BRAND', 'Product_Stage', 'RMG', 'CM_RM', 'CM_Trait', 'ENTRY_MEAN'), 
         c('Product_H', 'Brand_Abbrev_H', 'BRAND_H', 'Product_Stage_H', 'Prod_RM_Group', 'CM_RM_H', 'CM_Trait_H', 'TRAIT_VALUE_H'))
setnames(comparison, c('PRODUCT_NAME_Alias', 'Brand', 'BRAND', 'Product_Stage', 'CM_RM', 'CM_Trait', 'ENTRY_MEAN'), 
         c('Product_C', 'Brand_Abbrev_C', 'BRAND_C', 'Product_Stage_C', 'CM_RM_C', 'CM_Trait_C', 'TRAIT_VALUE_C'))

# merge with loc RM data
head <- merge(head, loc.rm, by = c('COUNTY', 'STATE', 'COUNTRY'), all.x = TRUE)

# merge head and comparison
head.comp <- merge(head, comparison,  by =c("Year", "MIDAS_FIELD_ID"), allow.cartesian=TRUE)

# compute RM and trait value difference between head and comparison
head.comp[, c("RM_Diff", "Trait_Value_Diff") := list((CM_RM_H - CM_RM_C), (TRAIT_VALUE_H - TRAIT_VALUE_C))]

# keep any records with RM difference: -3 and 1 (Note: CP needs 3 days shorter and 1 day longer than our test products)
#head.comp.rm <- head.comp[RM_Diff >= -3 & RM_Diff <= 1]
#head.comp.rm <- head.comp[RM_Diff >= -1 & RM_Diff <= 3] 
head.comp.rm <- head.comp[RM_Diff >= -2 & RM_Diff <= 2] 
# to remove duplicate records
head.comp.rm$Product_H <- as.character(head.comp.rm$Product_H)
head.comp.rm$Product_C <- as.character(head.comp.rm$Product_C)
h2h.final.mst <- head.comp.rm[Product_H != Product_C]

h2h.final.mst[, CM_Trait_Matched_Flag := ifelse((CM_Trait_H %in% c("SS", "Qrome") & CM_Trait_C %in% c("SS", "Qrome")) |
                                              (CM_Trait_H %in% c("TRE", "VT", "VT2") & CM_Trait_C %in% c("TRE", "VT", "VT2"))
                                            , 'T', 'F')]

#head.comp[, BR_FIELD_ID := NULL]
# h2h.final.mst[, Prod_RM_Group := as.character(cut(CM_RM_H, breaks=c(60, 72, 77, 82, 87, 92, 97, 102, 107, 112, 117, 122, 127, 132),
#                                               labels = c(70, 75, 80, 85, 90, 95, 100, 105, 110, 115, 120, 125, 130),
#                                               include.lowest=TRUE, right = TRUE))]

h2h.final.mst[, Loc_RM_Flag := ifelse(abs(as.numeric(Prod_RM_Group) - as.numeric(LOC_RM)) <= 5, 'T', 'F')]
setnames(h2h.final.mst, 'FIELD_LOC', 'LOCATION_REF_ID')

h2h.final.mst[, Loc_Field := paste0(LOCATION_REF_ID, ":", FIELD_NAME)]
# head.comp.rm5[, RM_Range := ifelse(Pipeline %in% c(70, 75, 80, 85, 90), 'RM70_90',
#                                    ifelse(Pipeline %in% c(95, 100, 105), 'RM95_105',
#                                           ifelse(Pipeline %in% c(110, 115, 120), 'RM110_120', NA)))]
#head.comp[, BR_FIELD_ID := NULL]
h2h.final.mst<- merge(h2h.final.mst,prod.segmt,  by =c("COUNTRY","STATE","COUNTY"), all.x =TRUE)

h2h.final.flag <- h2h.final %>% 
  distinct(MIDAS_FIELD_ID, Product_H, Product_C, Yld_Diff_75_flag)
# View(h2h.final %>% 
#        filter(FIELD_ID == 879557023426548,
#               TEST_SET_ENTRY_ID_H == 879556988713744,
#               TEST_SET_ENTRY_ID_C == 879556990022859))
# View(h2h.final.flag %>% 
#        group_by(FIELD_ID, TEST_SET_ENTRY_ID_H, TEST_SET_ENTRY_ID_C) %>% 
#        mutate(n = n()) %>% 
#        filter(n > 1))

h2h.final.mst.flag <- h2h.final.mst %>% 
  left_join(h2h.final.flag, by = c('MIDAS_FIELD_ID', 'Product_H', 'Product_C'))


h2h.match.df <- h2h.final.mst.flag[Yld_Diff_75_flag == 'T' &
                            CM_Trait_Matched_Flag == 'T' &
                            Loc_RM_Flag == 'T']
h2h.match.df[, loc_count := length(unique(MIDAS_FIELD_ID)), by = c('Prod_RM_Group', 'Product_H', 'Product_C')]
h2h.match.df[, max_rm_group_loc_count := max(loc_count), by = 'Prod_RM_Group']
h2h.match.df[, loc_count_flag := ifelse((max_rm_group_loc_count >= 20 & loc_count >= 10) |
                                          max_rm_group_loc_count < 20, 'T', 'F')]

# remove any reocrd does not not meet loc count criteria
h2h.match.df.final <- h2h.match.df[loc_count_flag == 'T']
h2h.match.df.final[, c('loc_count', 'max_rm_group_loc_count') := NULL]

# remove duplicate records
setkey(h2h.match.df.final, NULL)
h2h.match.df.final <- unique(h2h.match.df.final)

# add actual rm information
h2h.match.df.final <- h2h.match.df.final %>% 
  left_join(actual.rm, by = c("MIDAS_FIELD_ID"))

# include cm product age for filling product age
# prod.age.h.raw <- unique(data.table(s3read_using(FUN = read.csv,
#                                                  bucket = "bay-breeding-np-nadit-635590664227",            
#                                                  object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2020/2020_US_CORN_AGE.csv",
#                                                  stringsAsFactors = F)))
# 
# prod.age.h <- prod.age.h.raw[!is.na(PROJECTED_AGE)]
# prod.age.h <- prod.age.h %>% 
#   select(PRODUCT_NAME, PROJECTED_AGE_H = PROJECTED_AGE) %>% 
#   mutate(
#     Product_H = gsub("RIB","",PRODUCT_NAME),
#     PROJECTED_AGE_H = as.character(PROJECTED_AGE_H)
#   ) %>% 
#   select(-PRODUCT_NAME) %>% 
#   distinct()
# 
# # no duplicated competitor product name
# prod.age.c.raw <- unique(data.table(s3read_using(FUN = read.csv,
#                                                  bucket = "bay-breeding-np-nadit-635590664227",            
#                                                  object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2020/PN_Commercial_Age_2020.csv",
#                                                  stringsAsFactors = F)))
# 
# 
# prod.age.c <- prod.age.c.raw %>% 
#   select(Product_C = hybrid, PROJECTED_AGE_C = Product.Age.2021) %>% 
#   distinct()

h2h.match.df.final2.mst <- h2h.match.df.final %>% 
  left_join(prod.age.h, by = c("Product_H")) %>% 
  left_join(prod.age.c, by = c("Product_C"))
h2h.match.df.final2.mst$OBSRVTN_REF_CD <-  "MST_BE"

setnames(h2h.match.df.final2, c("FIELD_LOC" , "Yield_H", "Yield_C", "Yield_Diff"), c("LOCATION_REF_ID", "TRAIT_VALUE_H", "TRAIT_VALUE_C", "Trait_Value_Diff"))
h2h.match.df.final2$SEASON <- '2022:04'
h2h.match.df.final2[, c("CM_TRAIT_H", "CM_TRAIT_C", "updated_date") := NULL]
h2h.match.df.final2[, OBSRVTN_REF_CD := "YLD_BE"]

setnames(h2h.match.df.final2.mst, "MIDAS_FIELD_ID", "FIELD_ID")

# # merge with fubgicide spray dataset - to do uncomment the block below
#h2h.match.df.final2.mst <- merge(h2h.match.df.final2.mst, spray.fields, by = 'FIELD_ID', all.x = TRUE)

# merge with TarSpot data
h2h.match.df.final2.mst <- merge(h2h.match.df.final2.mst, tarspot.df, by = 'FIELD_ID', all.x = TRUE)

# merge with stress data
#h2h.match.df.final2.mst <- merge(h2h.match.df.final2.mst, stress.2021, by = 'FIELD_ID', all.x = TRUE)

h2h.mst.yld <- rbind(h2h.match.df.final2, h2h.match.df.final2.mst)

h2h.mst.yld[, updated_date := format(Sys.time(), "%b_%d_%Y_%H_%M_%S")]

# h2h.mst.yld <- h2h.match.df.final2 %>% 
#   mutate(OBSRVTN_REF_CD = "YLD_BE") %>% 
#   rename("TRAIT_VALUE_H" = "Yield_H",
#          "TRAIT_VALUE_C" = "Yield_C",
#          "Trait_Value_Diff" = "Yield_Diff") %>% 
#   bind_rows(h2h.match.df.final2.mst %>% 
#               mutate(OBSRVTN_REF_CD = "MST_BE",
#                      updated_date = format(Sys.time(), "%b_%d_%Y_%H_%M_%S"))) %>% 
#     distinct()

# View(h2h.mst.yld %>% 
#        group_by(Product_H, Product_C, OBSRVTN_REF_CD) %>% 
#        summarise(unique_field = length(unique(FIELD_ID))) %>% 
#        pivot_wider(names_from = OBSRVTN_REF_CD,
#                    values_from = unique_field) %>% 
#        filter(MST_BE > YLD_BE))

# since we don't have YLD_DIFF_LESS_75 flag for MST, potentially MST will have more data points
# h2h.mst.yld.final <- h2h.mst.yld %>% 
#   group_by(FIELD_ID, Product_H, Product_C) %>% 
#   mutate(n = length(unique(OBSRVTN_REF_CD))) %>% 
#   filter(n == 2 | (n == 1 & OBSRVTN_REF_CD == "YLD_BE"))

s3write_using(h2h.mst.yld,FUN = write.csv, bucket = "bay-breeding-np-nadit-635590664227",
              object = paste0("projects/nabd/commercial_report/corn/corn_H2H_2020_breeding_data/NA_Corn_P4_CM_ByField_H2H_Daily_2020_Spotfire.csv"),row.names= FALSE)

# t=em.good[PRODUCT_NAME_Alias =='DKC69-99']
# t1=head.comp[Product_H=='DKC69-99']
# t2=head.comp.rm[Product_H =='DKC69-99']
# t3=h2h.final[Product_H =='DKC69-99']
# t4=h2h.match.df[Product_H =='DKC69-99']
# t5=h2h.match.df.final[Product_H =='DKC69-99']
# t6=h2h.match.df.final2[Product_H =='DKC69-99']




  