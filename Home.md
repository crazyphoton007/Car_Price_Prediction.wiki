temp_merge_trait <- merge(entry_dt_trait_0, trait_dt, by.x=c("crops","questioncode"), by.y=c("crop","questioncode"))
table(temp_merge_trait$crops)


unique(trait_dt$crop)

temp_merge_unit <- merge(temp_merge_trait, unit_dt, by.x=c("region","crops","uomcode"), by.y=c("region","crop","unit_old"))
table(temp_merge_unit$crops)


unique(unit_dt$crop)

sum(is.na(temp_merge_trait$crops))
sum(is.na(temp_merge_unit$crops))

unique(entry_dt_trait_0[entry_dt_trait_0$crops == "Soybeans",]$questioncode)
 
