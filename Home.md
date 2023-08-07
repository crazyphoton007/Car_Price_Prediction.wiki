3.	Verify only report products under following brand for each crop:
a.	Corn: Dekalb & Channel
b.	Soybean: Asgrow, Channel, and Deklab
c.	Cotton: Deltapine
d.	Wheat: Wesbred
e.	Canola: Dekalb


get_latest(log_file,app_dir)
log_df <<- fread(paste0(app_dir,'/',log_file),colClasses='character',na.strings = c('',NA,'NA'))
