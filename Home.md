bq_table_upload(
  bq_table('bcs-breeding-nam-data-team.tmp_dataset1.na_corn_p4_cm_by_field_h2h_daily'), 
  h2h.match.df.final2, 
  write_disposition = "WRITE_TRUNCATE"
)


Error in is.string(dataset) : 
  argument "dataset" is missing, with no default