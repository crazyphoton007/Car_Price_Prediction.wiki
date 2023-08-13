date_to_week_mapping$date_as_date <- as.Date(date_to_week_mapping$date, format="%m/%d/%Y")

today_as_date <- as.Date(today_date, format="%m/%d/%Y")


this_week <- date_to_week_mapping %>%
     filter(date_as_date == today_as_date)

print(this_week)
