> h2h.match.df.final2[apply(is.na(h2h.match.df.final2), 1,any)]
     FIELD_NAME                  COUNTRY          STATE         COUNTY Year EXPER_STAGE_REF_ID  Product_H Brand_Abbrev_H BRAND_H Product_Stage_H Prod_RM_Group CM_RM_H CM_Trait_H CM_TRAIT_NAME_H FIELD_LONGITUDE FIELD_LATITUDE TRAIT_VALUE_H LOC_RM
  1:    GAAE.01 United States of America        Georgia  Coffee County 2023                 P4   DKC68-35             DK  DEKALB              ND           120     118         VT        VT2P/TRE       -82.98189       31.62859      190.5259    120
  2:    GAAE.01 United States of America        Georgia  Coffee County 2023                 P4   DKC68-35             DK  DEKALB              ND           120     118         VT        VT2P/TRE       -82.98189       31.62859      190.5259    120
  3:    GAAE.01 United States of America        Georgia  Coffee County 2023                 P4  218-44STX             CH CHANNEL              PR           120     118         SS              SS       -82.98189       31.62859      175.2886    120
  4:    GAAE.01 United States of America        Georgia  Coffee County 2023                 P4 218-44VT2P             CH CHANNEL              PR           120     118         VT        VT2P/TRE       -82.98189       31.62859      184.8120    120
  5:    GAAE.01 United States of America        Georgia  Coffee County 2023                 P4 218-44VT2P             CH CHANNEL              PR           120     118         VT        VT2P/TRE       -82.98189       31.62859      184.8120    120
 ---                                                                                                                                                                                                                                                 
370: NCDE.01.01 United States of America North Carolina Sampson County 2023                 P4  218-55TRE             CH CHANNEL              ND           120     118         VT        VT2P/TRE       -78.28143       35.25977      245.6559    120
371: NCDE.01.01 United States of America North Carolina Sampson County 2023                 P4  218-55TRE             CH CHANNEL              ND           120     118         VT        VT2P/TRE       -78.28143       35.25977      245.6559    120
372: NCDE.01.01 United States of America North Carolina Sampson County 2023                 P4   DKC70-45             DK  DEKALB              ND           120     120         VT        VT2P/TRE       -78.28143       35.25977      251.1535    120
373: NCDE.01.01 United States of America North Carolina Sampson County 2023                 P4   DKC70-45             DK  DEKALB              ND           120     120         VT        VT2P/TRE       -78.28143       35.25977      251.1535    120
374: NCDE.01.01 United States of America North Carolina Sampson County 2023                 P4   DKC70-45             DK  DEKALB              ND           120     120         VT        VT2P/TRE       -78.28143       35.25977      251.1535    120
     Product_C Brand_Abbrev_C BRAND_C Product_Stage_C CM_RM_C CM_Trait_C CM_TRAIT_NAME_C TRAIT_VALUE_C RM_Diff Trait_Value_Diff RM_Diff_2_Flag RM_Diff_1_3_Flag Yld_Diff_75_flag CM_Trait_Matched_Flag Loc_RM_Flag  Loc_Field NA_ProdSegmt loc_count_flag
  1:  P1847AML             CP PIONEER              CM     118         VT        VT2P/TRE      211.2367       0      -20.7108829           TRUE             TRUE                T                     T           T    GAAE.01   South East              T
  2:  P1870YHR             CP PIONEER              CM     118         VT        VT2P/TRE      155.2012       0       35.3246182           TRUE             TRUE                T                     T           T    GAAE.01   South East              T
  3:    P1828Q             CP PIONEER              CM     118         SS               Q      188.0735       0      -12.7848901           TRUE             TRUE                T                     T           T    GAAE.01   South East              T
  4:  P1847AML             CP PIONEER              CM     118         VT        VT2P/TRE      211.2367       0      -26.4247715           TRUE             TRUE                T                     T           T    GAAE.01   South East              T
  5:  P1870YHR             CP PIONEER              CM     118         VT        VT2P/TRE      155.2012       0       29.6107296           TRUE             TRUE                T                     T           T    GAAE.01   South East              T
 ---                                                                                                                                                                                                                                                     
370:  P1847AML             CP PIONEER              CM     118         VT        VT2P/TRE      245.0189       0        0.6369923           TRUE             TRUE                T                     T           T NCDE.01.01    Carolinas              T
371:  P1870YHR             CP PIONEER              CM     118         VT        VT2P/TRE      209.0586       0       36.5973203           TRUE             TRUE                T                     T           T NCDE.01.01    Carolinas              T
372:   P1828AM             CP PIONEER              CM     118         VT        VT2P/TRE      201.7160       2       49.4375170           TRUE             TRUE                T                     T           T NCDE.01.01    Carolinas              T
373:  P1847AML             CP PIONEER              CM     118         VT        VT2P/TRE      245.0189       2        6.1345494           TRUE             TRUE                T                     T           T NCDE.01.01    Carolinas              T
374:  P1870YHR             CP PIONEER              CM     118         VT        VT2P/TRE      209.0586       2       42.0948775           TRUE             TRUE                T                     T           T NCDE.01.01    Carolinas              T
     ACTUAL_RM PROJECTED_AGE_H PROJECTED_AGE_C OBSRVTN_REF_CD
  1:        NA               0               3         YLD_BE
  2:        NA               0               4         YLD_BE
  3:        NA               6               4         YLD_BE
  4:        NA               6               3         YLD_BE
  5:        NA               6               4         YLD_BE
 ---                                                         
370:        NA               0               3         YLD_BE
371:        NA               0               4         YLD_BE
372:        NA               0               4         YLD_BE
373:        NA               0               3         YLD_BE
374:        NA               0               4         YLD_BE



library(data.table) 
> for (j in names(h2h.match.df.final2)) { set(h2h.match.df.final2, which(is.na(h2h.match.df.final2[[j]])), j, value = "")  } 
> bq_table_upload('bcs-breeding-nam-data-team.tmp_dataset1.na_corn_p4_cm_by_field_h2h_daily', h2h.match.df.final2) 

Auto-refreshing stale OAuth token. Error: Error while reading data, error message: JSON table encountered too many errors, giving up. Rows: 1; errors: 1. Please look into the errors[] collection for more details. [invalid]

