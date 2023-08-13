library(rmarkdown)
library(lubridate)
library(aws.s3)
library(tidyverse)
Sys.setenv(TZ = "America/Chicago")
date_to_week_mapping <- s3read_using(
  read.csv, 
  bucket = "bay-breeding-np-nadit-635590664227",
  object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2023/corn_date_to_week_mapping_2023.csv",
  stringsAsFactors = F
)

date_to_week_mapping$date <- lubridate::mdy(date_to_week_mapping$date)

this_week <- date_to_week_mapping %>% 
  filter(
    date == format(Sys.time(), "%Y-%m-%d") 
  )
this_week <- this_week[1, 2]

# overwrite this week for testing : WARNING - make sure to comment this out
#this_week <- "week99"
st=format(Sys.time(), "%b_%d_%Y")
outfile = paste0("NA_2023_Corn_Commercial_Product_Performance_Report_",st, "_", this_week, ".pdf")
rmarkdown::render("Corn_Commercial_Report.Rmd", output_format = "pdf_document",
                  output_file = paste0("outputfiles_2023/commercial_2023/", outfile),
                  envir = new.env())
put_object(file=paste0("outputfiles_2023/commercial_2023/", outfile),
           bucket = "bay-breeding-np-nadit-635590664227/projects/nabd/commercial_report/corn/outputfiles/commercial_2023", 
           object = outfile)

################################################################################################################################################################
#generate HTML in a string
# s <- "mailto:matthew.brandt@monsanto.com"
# html_string <- paste0("
# <head>
#   <title>",Sys.Date()," - Corn Commercial Product Performance Report without Comments","</title>
# </head>
# <body>
#   <h2>2019 Corn Product Performance Report </h2>
#   <h3>For any questions or comments please contact: </h3> 
#   <a href=",s,"> Matthew Brandt </a>
# </body>
# ")
# write(html_string, "email.html")



***********

```{r data}
date_to_week_mapping <- s3read_using(
  read.csv, 
  bucket = "bay-breeding-np-nadit-635590664227",
  object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2023/corn_date_to_week_mapping.csv",
  stringsAsFactors = F
)
generate_current_week_filename <- function(bucket = "bay-breeding-np-nadit-635590664227", folder, date_to_week_mapping) {
  this_week <- date_to_week_mapping %>% 
    filter(
      date == format(Sys.time(), "%Y-%m-%d") 
    )
  this_week <- this_week[1, 2]
  ####################################################################################
  # overwrite this week for testing. To DO: this line will be comment out
  #this_week <- "week99"
  ####################################################################################
  list_objects <- get_bucket_df(bucket = bucket,
           prefix = folder)
  keys <- list_objects$Key
  keys_no_extension <- tools::file_path_sans_ext(keys)
  key <- keys[str_sub(keys_no_extension, -6, -1) == this_week]
  if(length(key) == 1) {
    return(key)
  } else if (length(key) > 1) {
    stop("mutiple week data available")
  }
  return(key)
}

file_name <- generate_current_week_filename(folder = "projects/nabd/commercial_report/corn/corn_H2H_2023_weeklydata/",
                                            date_to_week_mapping = date_to_week_mapping)

file_name <- generate_current_week_filename(folder = "projects/nabd/commercial_report/corn/corn_H2H_2022_weeklydata/",
                                            date_to_week_mapping = date_to_week_mapping)

file_name_previous <- generate_current_week_filename(folder = "projects/nabd/commercial_report/corn/corn_H2H_2021_weeklydata/",
                                                     date_to_week_mapping = date_to_week_mapping)

file_name_previous_previous <- generate_current_week_filename(folder = "projects/nabd/commercial_report/corn/corn_H2H_2020_weeklydata/",
                                                     date_to_week_mapping = date_to_week_mapping)

file_name_previous_4years <- generate_current_week_filename(folder = "projects/nabd/commercial_report/corn/corn_H2H_2019_weeklydata/",
                                                      date_to_week_mapping = date_to_week_mapping)

file_name_previous_5years <- generate_current_week_filename(folder = "projects/nabd/commercial_report/corn/corn_H2H_2018_weeklydata/",
                                                      date_to_week_mapping = date_to_week_mapping)

Quitting from lines 583-642 (Corn_Commercial_Report.Rmd) 
Error in generate_current_week_filename(folder = "projects/nabd/commercial_report/corn/corn_H2H_2023_weeklydata/",  : 
  mutiple week data available


