this_week <- date_to_week_mapping %>% 
    filter(date == format(Sys.time(), "%Y-%m-%d")) 
this_week <- this_week[1, 2]


list_objects <- get_bucket_df(bucket = bucket, prefix = folder)
keys <- list_objects$Key
keys_no_extension <- tools::file_path_sans_ext(keys)
key <- keys[str_sub(keys_no_extension, -6, -1) == this_week]


if(length(key) == 1) {
    return(key)
} else if (length(key) > 1) {
    stop("mutiple week data available")
}
return(key)


Quitting from lines 583-646 (Corn_Commercial_Report.Rmd) 
Error in if (grepl("^s3://", x)) { : argument is of length zero
