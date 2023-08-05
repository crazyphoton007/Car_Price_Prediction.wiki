common_codes_corn <- intersect(unique(entry_dt_trait_0[entry_dt_trait_0$crops == "Corn",]$questioncode), 
                               unique(trait_dt[trait_dt$crop == "Corn",]$questioncode))
length(common_codes_corn)

common_codes_soybeans <- intersect(unique(entry_dt_trait_0[entry_dt_trait_0$crops == "Soybeans",]$questioncode), 
                                  unique(trait_dt[trait_dt$crop == "Soybeans",]$questioncode))
length(common_codes_soybeans)


nrow(entry_dt_trait_0[entry_dt_trait_0$crops == "Corn",])
nrow(entry_dt_trait_0[entry_dt_trait_0$crops == "Soybeans",])

# Filter the data to only have rows with question codes that are also in trait_dt
filtered_entry_dt_trait_0 <- entry_dt_trait_0[entry_dt_trait_0$crops %in% c("Corn", "Soybeans") & 
                                             entry_dt_trait_0$questioncode %in% c(common_codes_corn, common_codes_soybeans),]

nrow(filtered_entry_dt_trait_0)


head(unique(filtered_entry_dt_trait_0$some_column))
head(unique(some_other_data$some_column))
