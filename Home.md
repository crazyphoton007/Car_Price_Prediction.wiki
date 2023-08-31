project_id <- "bcs-breeding-nam-data-team"
dataset_id <- "tmp_dataset1"
table_id <- "na_corn_p4_cm_by_field_h2h_daily"

bq_table_upload(
  bq_table(project_id, dataset_id, table_id), 
  h2h.match.df.final2, 
  write_disposition = "WRITE_TRUNCATE"
)
