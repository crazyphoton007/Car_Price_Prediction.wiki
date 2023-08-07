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

# Initialize an empty data frame to store the results
filtered_data <- data.frame()

# Extract data for each crop
for (crop in names(allowed_brands)) {
  # Get the data for this crop and the allowed brands
  crop_data <- subset(second_merge, crops == crop & brand %in% allowed_brands[[crop]])
  
  # Append to the results data frame
  filtered_data <- rbind(filtered_data, crop_data)
}

# Now, filtered_data contains only the rows for the specified brands of each crop.

***********************************************


> str(log_df)
Classes ‘data.table’ and 'data.frame':	4753 obs. of  4 variables:
 $ USER     : chr  "nobody" "nobody" "nobody" "nobody" ...
 $ NODE     : chr  "domino_run_5e271b54cff47e000849c4ba" "domino_run_5e271b54cff47e000849c4ba" "domino_run_5e271b54cff47e000849c4ba" "domino_run_5e271b54cff47e000849c4ba" ...
 $ DATE_TIME: chr  "20200121161914" "20200121162859" "20200121162937" "20200121162956" ...
 $ DOWNLOAD : chr  NA NA "/tmp/RtmpAv2akz/selected_data_20200121162937_4024" "/tmp/RtmpAv2akz/selected_data_20200121162956_3329" ...
 - attr(*, ".internal.selfref")=<externalptr>
