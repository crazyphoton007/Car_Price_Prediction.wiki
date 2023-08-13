date_to_week_mapping$date_as_date <- as.Date(date_to_week_mapping$date, format="%m/%d/%Y")
date_to_week_mapping$date <- format(date_to_week_mapping$date_as_date, "%Y-%m-%d")



today_as_date <- Sys.Date()
today_date <- as.character(today_as_date)


# ... (your previous lines of code, if any)

# Printing the top rows of the mapping dataframe
print(head(date_to_week_mapping))

# Convert the date column to the new format and make it a Date class
date_to_week_mapping$date_as_date <- as.Date(date_to_week_mapping$date, format="%m/%d/%Y")
date_to_week_mapping$date <- format(date_to_week_mapping$date_as_date, "%Y-%m-%d")

# Get today's date as a Date object and its string representation in the format %Y-%m-%d
today_as_date <- Sys.Date()
today_date <- as.character(today_as_date)

# Filter your dataframe to get the week for today's date
this_week <- date_to_week_mapping %>% 
    filter(date_as_date == today_as_date)

# Print out the result
print(this_week)

# ... (rest of your code)
