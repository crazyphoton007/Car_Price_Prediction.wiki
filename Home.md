library(bigrquery)

# Set up your parameters
project_id <- "bcs-breeding-nam-data-team"
dataset_id <- "tmp_dataset1"
table_id <- "na_corn_p4_cm_by_field_h2h_daily"

# Clear all rows from the table
sql <- paste0("DELETE FROM `", project_id, ".", dataset_id, ".", table_id, "` WHERE TRUE")
bq_project_query(project_id, sql)

# Now upload the new data
bq_table_upload(
  bq_table(project_id, dataset_id, table_id), 
  h2h.match.df.final2, 
  write_disposition = "WRITE_APPEND"
)
