table(entry_dt_0[entry_dt_0$crops %in% c("Corn", "Soybeans"),]$ea_isdeactivated)


temp_merge_trait <- merge(entry_dt_trait_0, trait_dt, by.x=c("crops","questioncode"), by.y=c("crop","questioncode"))
table(temp_merge_trait$crops)

temp_merge_unit <- merge(temp_merge_trait, unit_dt, by.x=c("region","crops","uomcode"), by.y=c("region","crop","unit_old"))
table(temp_merge_unit$crops)


unique(temp_merge_trait[, .(region, crops, uomcode)])

unique(unit_dt[, .(region, crop, unit_old)])


