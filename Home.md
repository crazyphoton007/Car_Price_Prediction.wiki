common_corn_codes <- intersect(unique(entry_dt_trait_0[entry_dt_trait_0$crops == "Corn",]$questioncode),
                               unique(trait_dt[trait_dt$crop == "Corn",]$questioncode))

common_soybean_codes <- intersect(unique(entry_dt_trait_0[entry_dt_trait_0$crops == "Soybeans",]$questioncode),
                                 unique(trait_dt[trait_dt$crop == "Soybeans",]$questioncode))

entry_dt_trait_0_filtered <- entry_dt_trait_0[(
    (crops == "Corn" & questioncode %in% common_corn_codes) |
    (crops == "Soybeans" & questioncode %in% common_soybean_codes)
), ]

temp_merge_trait_filtered <- merge(entry_dt_trait_0_filtered, trait_dt, 
                                   by.x=c("crops","questioncode"), 
                                   by.y=c("crop","questioncode"))


table(temp_merge_trait_filtered$crops)
