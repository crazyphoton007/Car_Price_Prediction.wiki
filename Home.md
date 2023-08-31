project_id <- "your-project-id"
dataset_id <- "tmp_dataset1"
table_id <- "na_corn_p4_cm_by_field_h2h_daily"
billing <- project_id  # Typically the billing project is the same as your project_id, but can be different

# Assuming h2h.match.df.final2 is the dataframe you want to upload
job <- bigrquery::insert_upload_job(
  project = billing,
  dataset = dataset_id,
  table = table_id,
  data = h2h.match.df.final2,
  write_disposition = "WRITE_TRUNCATE"  # This will overwrite the existing table
)

# Wait for the job to complete
bigrquery::wait_for(job)



