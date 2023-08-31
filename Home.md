library(bigrquery)

project_id <- "bcs-breeding-nam-data-team"
dataset_id <- "tmp_dataset1"
table_id <- "na_corn_p4_cm_by_field_h2h_daily"
full_table_id <- paste(project_id, dataset_id, table_id, sep = ".")

# Check if table exists
table_exists <- bq_table_exists(bq_table(project_id, dataset_id, table_id))

# If table exists, check if it's empty
if (table_exists) {
    sql <- paste0("SELECT COUNT(*) as num_rows FROM `", full_table_id, "`")
    num_rows_query <- bq_project_query(project_id, sql)
    result <- bq_table_download(num_rows_query)
    num_rows <- result$num_rows[1] # Get the first element

    if (num_rows > 0) {
        # Overwrite the table if it's not empty
        bq_table_upload(bq_table(project_id, dataset_id, table_id), h2h.match.df.final2, write_disposition = "WRITE_TRUNCATE")
    } else {
        # Just upload the data if the table is empty
        bq_table_upload(bq_table(project_id, dataset_id, table_id), h2h.match.df.final2)
    }
} else {
    # Create and upload the data if the table doesn't exist
    bq_table_create(bq_table(project_id, dataset_id, table_id))
    bq_table_upload(bq_table(project_id, dataset_id, table_id), h2h.match.df.final2)
}
