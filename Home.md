# Convert the date column from character to Date class
date_to_week_mapping$date <- lubridate::mdy(date_to_week_mapping$date)

# Check if conversion was successful
class(date_to_week_mapping$date)
head(date_to_week_mapping$date)

# Now filter using Sys.Date()
this_week <- date_to_week_mapping %>% filter(date == Sys.Date())

# Print the result
print(this_week)
