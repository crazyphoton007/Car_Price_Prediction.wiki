# Try uploading just the first 10 rows
bq_table_upload(bq_table(project_id, dataset_id, table_id), head(h2h.match.df.final2, 10), write_disposition = "WRITE_TRUNCATE")
