library(rmarkdown)

library(aws.s3)
library(tidyverse)
Sys.setenv(TZ = "America/Chicago")
date_to_week_mapping <- s3read_using(
  read.csv,
  bucket = "bay-breeding-np-nadit-635590664227",
  object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2023/corn_date_to_week_mapping.csv",
  stringsAsFactors = F
)
this_week <- date_to_week_mapping %>%
  filter(
    date == format(Sys.time(), "%Y-%m-%d")
  )
# this_week <- this_week[1, 2]

# overwrite this week for testing : WARNING - make sure to comment this out
this_week <- "week99"

st=format(Sys.time(), "%b_%d_%Y")
outfile = paste0("NA_2023_Corn_Commercial_Product_Performance_Report_RM2_2_",st, "_", this_week, ".pdf")
rmarkdown::render("commercial_report_rm2_2_with_comment.Rmd", output_format = "pdf_document",
                  output_file = paste0("outputfiles_2023/commercial_2023/", outfile),
                  envir = new.env())


> library(rmarkdown)
> 
> library(aws.s3)
> library(tidyverse)
> Sys.setenv(TZ = "America/Chicago")
> date_to_week_mapping <- s3read_using(
+   read.csv,
+   bucket = "bay-breeding-np-nadit-635590664227",
+   object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2023/corn_date_to_week_mapping.csv",
+   stringsAsFactors = F
+ )
> this_week <- date_to_week_mapping %>%
+   filter(
+     date == format(Sys.time(), "%Y-%m-%d")
+   )
> this_week <- "week99"
> st=format(Sys.time(), "%b_%d_%Y")
> outfile = paste0("NA_2023_Corn_Commercial_Product_Performance_Report_RM2_2_",st, "_", this_week, ".pdf")
> rmarkdown::render("commercial_report_rm2_2_with_comment.Rmd", output_format = "pdf_document",
+                   output_file = paste0("outputfiles_2023/commercial_2023/", outfile),
+                   envir = new.env())
Error in abs_path(input) : 
  The file 'commercial_report_rm2_2_with_comment.Rmd' does not exist.
In addition: Warning message:
In normalizePath(path, winslash = winslash, mustWork = mustWork) :
  path[1]="commercial_report_rm2_2_with_comment.Rmd": No such file or directory