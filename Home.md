
> missing_data <- data.frame(
+     region = "NA", # replace with appropriate region or a vector of regions if multiple
+     crop = c("Soybeans", "Corn"),
+     unit_old = c(soybeans_uomcodes, corn_uomcodes),
+     # Include any other necessary columns here and fill with appropriate values
+ )
Error in data.frame(region = "NA", crop = c("Soybeans", "Corn"), unit_old = c(soybeans_uomcodes,  : 
  argument is missing, with no default
***********************
soybeans_uomcodes <- unique(first_merge[first_merge$crops == 'Soybeans',]$uomcode)
corn_uomcodes <- unique(first_merge[first_merge$crops == 'Corn',]$uomcode)

print(soybeans_uomcodes)
print(corn_uomcodes)

missing_data <- data.frame(
  region = "YOUR_REGION", # replace with appropriate region or a vector of regions if multiple
  crop = c("Soybeans", "Corn"),
  unit_old = c(soybeans_uomcodes, corn_uomcodes),
  # Include any other necessary columns here and fill with appropriate values
)

print(missing_data)



# Example for adding a record
unit_dt <- rbind(unit_dt, data.table(region = "your_region_value",
                                     crop = "Soybeans",
                                     unit_old = "your_uomcode_value",
                                     other_columns = "other_values..."))

# Example for updating a record
unit_dt[unit_dt$crop == "Soybeans" & unit_dt$unit_old == "your_current_uomcode_value", unit_old := "your_new_uomcode_value"]
