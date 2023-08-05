unique(temp_merge_trait[temp_merge_trait$crops %in% c("Corn", "Soybeans"), .(crops, uomcode)])

   crops   uomcode
1:  Corn       PCT
2:  Corn KG_PER_HL

unique(unit_dt[unit_dt$crop %in% c("Corn", "Soybeans") & region == "NA", .(crop, unit_old)])

   crop             unit_old
1:     Corn              Percent
2:     Corn     Quintals/Hectare
3:     Corn Kilograms/Hectoliter
4: Soybeans              Percent
5: Soybeans     Quintals/Hectare


temp_test_merge <- merge(
  temp_merge_trait[crops %in% c("Corn", "Soybeans") & region == "NA"],
  unit_dt[crop %in% c("Corn", "Soybeans") & region == "NA"],
  by.x=c("crops","uomcode"),
  by.y=c("crop","unit_old")
)
dim(temp_test_merge)

temp_test_merge_corn <- merge(
  temp_merge_trait[crops == "Corn" & region == "NA"],
  unit_dt[crop == "Corn" & region == "NA"],
  by.x=c("crops", "uomcode"),
  by.y=c("crop", "unit_old")
)
dim(temp_test_merge_corn)

