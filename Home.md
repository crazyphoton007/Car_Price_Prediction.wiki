print(head(date_to_week_mapping))
today_date <- format(Sys.time(), "%m/%d/%Y")
print(today_date)


this_week <- date_to_week_mapping %>% 
  filter(date == today_date)
print(this_week)


str(date_to_week_mapping)
date_to_week_mapping$date <- as.character(date_to_week_mapping$date)


this_week <- date_to_week_mapping %>% 
  filter(date == "08/13/2023")
print(this_week)
