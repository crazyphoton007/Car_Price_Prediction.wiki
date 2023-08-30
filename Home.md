> bq_table_create('bcs-breeding-nam-data-team.tmp_dataset1.na_corn_p4_cm_by_field_h2h_daily', fields = h2h.match.df.final2)
<bq_table> bcs-breeding-nam-data-team.tmp_dataset1.na_corn_p4_cm_by_field_h2h_daily

> bq_table_upload('bcs-breeding-nam-data-team.tmp_dataset1.na_corn_p4_cm_by_field_h2h_daily', h2h.match.df.final2)
Running job 'bcs-breeding-nam-data-team.job_9f1-ni13N1v-V7WH1REukUilFgTv.US' [-]  2s
Complete
Input:  334.22 kB
Output: 110.58 kB


> bq_table_upload('bcs-breeding-nam-data-team.tmp_dataset1.na_corn_p4_cm_by_field_h2h_daily', h2h.match.df.final2)
Error: Already Exists: Table bcs-breeding-nam-data-team:tmp_dataset1.na_corn_p4_cm_by_field_h2h_daily [duplicate]


