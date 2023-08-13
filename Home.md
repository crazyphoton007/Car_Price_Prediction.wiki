> head(date_to_week_mapping)
      date    week
1 8/1/2023 week0-3
2 8/2/2023 week0-3
3 8/3/2023 week0-3
4 8/4/2023 week0-3
5 8/5/2023 week0-3
6 8/6/2023 week0-2
> str(date_to_week_mapping)
'data.frame':	153 obs. of  2 variables:
 $ date: chr  "8/1/2023" "8/2/2023" "8/3/2023" "8/4/2023" ...
 $ week: chr  "week0-3" "week0-3" "week0-3" "week0-3" ...
> head(date_to_week_mapping$date)
[1] "8/1/2023" "8/2/2023" "8/3/2023" "8/4/2023" "8/5/2023" "8/6/2023"
> class(date_to_week_mapping$date)
[1] "character"
> print(Sys.Date())
[1] "2023-08-12"
> test_date <- as.Date("2023-08-12")
> filtered_data <- date_to_week_mapping %>% filter(date == test_date)
> print(filtered_data)
[1] date week
<0 rows> (or 0-length row.names)
> this_week <- date_to_week_mapping %>% filter(date == Sys.Date())
> print(this_week)
[1] date week
<0 rows> (or 0-length row.names)