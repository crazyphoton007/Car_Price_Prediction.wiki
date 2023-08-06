> soybeans_uomcodes <- unique(first_merge[first_merge$crops == 'Soybeans',]$uomcode)
> corn_uomcodes <- unique(first_merge[first_merge$crops == 'Corn',]$uomcode)
> soybeans_match <- unique(unit_dt[unit_dt$unit_old %in% soybeans_uomcodes,]$unit_old)
> corn_match <- unique(unit_dt[unit_dt$unit_old %in% corn_uomcodes,]$unit_old)
> print(soybeans_match)
character(0)
> print(corn_match)
character(0)


# Example for adding a record
unit_dt <- rbind(unit_dt, data.table(region = "your_region_value",
                                     crop = "Soybeans",
                                     unit_old = "your_uomcode_value",
                                     other_columns = "other_values..."))

# Example for updating a record
unit_dt[unit_dt$crop == "Soybeans" & unit_dt$unit_old == "your_current_uomcode_value", unit_old := "your_new_uomcode_value"]
