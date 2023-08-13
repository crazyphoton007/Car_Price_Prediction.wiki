head(date_to_week_mapping)
str(date_to_week_mapping)

head(date_to_week_mapping$date)
class(date_to_week_mapping$date)


print(Sys.Date())


test_date <- as.Date("2023-08-12")  # Adjust this to the current date you're trying to filter by
filtered_data <- date_to_week_mapping %>% filter(date == test_date)
print(filtered_data)


this_week <- date_to_week_mapping %>% filter(date == Sys.Date())
print(this_week)
