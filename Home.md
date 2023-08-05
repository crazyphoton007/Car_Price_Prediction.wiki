table(entry_dt_0[entry_dt_0$crops %in% c("Corn", "Soybeans"),]$ea_isdeactivated)


temp_merge_trait <- merge(entry_dt_trait_0, trait_dt, by.x=c("crops","questioncode"), by.y=c("crop","questioncode"))
table(temp_merge_trait$crops)
