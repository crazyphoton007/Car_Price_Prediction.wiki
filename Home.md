temp_merge_trait <- merge(entry_dt_trait_0, trait_dt, by.x=c("crops","questioncode"), by.y=c("crop","questioncode"))
table(temp_merge_trait$crops)


unique(trait_dt$crop)
