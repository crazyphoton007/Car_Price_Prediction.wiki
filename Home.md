
test_df <- s3read_using(
    read.csv, 
    bucket = "bay-breeding-np-nadit-635590664227",
    object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2023/corn_date_to_week_mapping.csv",
    stringsAsFactors = F
)
print(head(test_df))


test_df$date <- lubridate::mdy(test_df$date)
print(head(test_df))




test_filename <- generate_current_week_filename(
    folder = "projects/nabd/commercial_report/corn/corn_H2H_2023_weeklydata/",
    date_to_week_mapping = date_to_week_mapping
)
print(test_filename)


result <- tryCatch({
    s3read_using(
        read.csv, 
        bucket = "bay-breeding-np-nadit-635590664227",
        object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2023/corn_date_to_week_mapping.csv",
        stringsAsFactors = F
    )
}, error = function(e) {
    return(e)
})
print(result)
