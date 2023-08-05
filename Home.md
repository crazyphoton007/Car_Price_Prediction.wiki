unique(temp_merge_trait[temp_merge_trait$crops %in% c("Corn", "Soybeans"), .(crops, uomcode)])

   crops   uomcode
1:  Corn       PCT
2:  Corn KG_PER_HL

unique(unit_dt[unit_dt$crop %in% c("Corn", "Soybeans") & region == "NA", .(crop, unit_old)])


temp_test_merge <- merge(
  temp_merge_trait[crops %in% c("Corn", "Soybeans") & region == "NA"],
  unit_dt[crop %in% c("Corn", "Soybeans") & region == "NA"],
  by.x=c("crops","uomcode"),
  by.y=c("crop","unit_old")
)
dim(temp_test_merge)
