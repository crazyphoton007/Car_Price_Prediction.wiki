list_objects <- get_bucket_df(bucket = bucket, prefix = folder)
keys <- list_objects$Key
print(list_objects)
print(keys)


this_week <- date_to_week_mapping %>% 
  filter(
    date == format(Sys.time(), "%Y-%m-%d") 
  )
print(this_week)
