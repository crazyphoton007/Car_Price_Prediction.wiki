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
> # this_week <- this_week[1, 2]
> 
> # overwrite this week for testing : WARNING - make sure to comment this out
> this_week <- "week99"
> 
> st=format(Sys.time(), "%b_%d_%Y")
> outfile = paste0("NA_2023_Corn_Commercial_Product_Performance_Report_RM2_2_",st, "_", this_week, ".pdf")
> rmarkdown::render("commercial-report_rm2_2_with_comment.Rmd", output_format = "pdf_document",
+                   output_file = paste0("outputfiles_2023/commercial_2023/", outfile),
+                   envir = new.env())


processing file: commercial-report_rm2_2_with_comment.Rmd
  |.                                                                                                                                                                             |   0%
   inline R code fragments

  |.                                                                                                                                                                             |   1%
label: setup (with options) 
List of 1
 $ include: logi FALSE

Continue the installation anyway? (Y/N) y
trying URL 'https://yihui.org/tinytex/TinyTeX-1.tar.gz'
Content type 'application/octet-stream' length 92211927 bytes (87.9 MB)
==================================================
downloaded 87.9 MB

tlmgr: setting option sys_bin to /home/ubuntu/.local/bin.
tlmgr: updating /home/ubuntu/.TinyTeX/tlpkg/texlive.tlpdb
tlmgr: setting default package repository to https://mirrors.mit.edu/CTAN/systems/texlive/tlnet
tlmgr: updating /home/ubuntu/.TinyTeX/tlpkg/texlive.tlpdb
tlmgr: package repository https://mirrors.mit.edu/CTAN/systems/texlive/tlnet (verified)
tlmgr: no updates available
Quitting from lines 44-75 (commercial-report_rm2_2_with_comment.Rmd) 
Error in library(gridExtra) : there is no package called 'gridExtra'