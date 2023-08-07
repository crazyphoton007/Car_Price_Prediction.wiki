3.	Verify only report products under following brand for each crop:
a.	Corn: Dekalb & Channel
b.	Soybean: Asgrow, Channel, and Deklab
c.	Cotton: Deltapine
d.	Wheat: Wesbred
e.	Canola: Dekalb

***************************
# List of allowed brands for each crop
allowed_brands <- list(
  Corn = c("Dekalb", "Channel"),
  Soybean = c("Asgrow", "Channel", "Deklab"),
  Cotton = c("Deltapine"),
  Wheat = c("Wesbred"),
  Canola = c("Dekalb")
)

# Check each crop
for (crop in names(allowed_brands)) {
  # Get the data for this crop
  crop_data <- second_merge[second_merge$crops == crop,]
  
  # Check if all the brands in the data are in the list of allowed brands
  if (all(crop_data$brand %in% allowed_brands[[crop]])) {
    print(paste(crop, "data is correct"))
  } else {
    print(paste(crop, "data contains brands not in the allowed list"))
  }
}
***********************************************


> str(log_df)
Classes ‘data.table’ and 'data.frame':	4753 obs. of  4 variables:
 $ USER     : chr  "nobody" "nobody" "nobody" "nobody" ...
 $ NODE     : chr  "domino_run_5e271b54cff47e000849c4ba" "domino_run_5e271b54cff47e000849c4ba" "domino_run_5e271b54cff47e000849c4ba" "domino_run_5e271b54cff47e000849c4ba" ...
 $ DATE_TIME: chr  "20200121161914" "20200121162859" "20200121162937" "20200121162956" ...
 $ DOWNLOAD : chr  NA NA "/tmp/RtmpAv2akz/selected_data_20200121162937_4024" "/tmp/RtmpAv2akz/selected_data_20200121162956_3329" ...
 - attr(*, ".internal.selfref")=<externalptr>
