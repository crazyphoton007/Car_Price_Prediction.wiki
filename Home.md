date_to_week_mapping <- s3read_using(
  read.csv,
  bucket = "bay-breeding-np-nadit-635590664227",
  object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2023/corn_date_to_week_mapping.csv",
  stringsAsFactors = F
)


generate_current_week_filename <- function(bucket = "bay-breeding-np-nadit-635590664227", folder, date_to_week_mapping) {
  
  # date_to_week_mapping$date <- lubridate::mdy(date_to_week_mapping$date)
  this_week <- date_to_week_mapping %>%
    filter(
      date == format(Sys.time(), "%Y-%m-%d"))

    

  # this_week <- this_week[1, 2]
  
 
  ####################################################################################
  # overwrite this week for testing. To DO: this line will be comment out
  # this_week <- "week99"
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

file_name_previous <- generate_current_week_filename(folder = "projects/nabd/commercial_report/corn/corn_H2H_2021_weeklydata/",
                                                     date_to_week_mapping = date_to_week_mapping)

file_name_previous_previous <- generate_current_week_filename(folder = "projects/nabd/commercial_report/corn/corn_H2H_2020_weeklydata/",
                                                     date_to_week_mapping = date_to_week_mapping)

file_name_previous_4years <- generate_current_week_filename(folder = "projects/nabd/commercial_report/corn/corn_H2H_2019_weeklydata/",
                                                      date_to_week_mapping = date_to_week_mapping)

file_name_previous_5years <- generate_current_week_filename(folder = "projects/nabd/commercial_report/corn/corn_H2H_2018_weeklydata/",
                                                      date_to_week_mapping = date_to_week_mapping)

# current year data: 2022
df<- data.table(s3read_using(FUN = read.csv,
              bucket = "bay-breeding-np-nadit-635590664227",
              object = file_name,
              stringsAsFactors = F,
              )
              )

#df <- df[0, ]
df <- df[Yld_Diff_Less100_flag == T]
df.d.p <- df[BRAND_GROUP_H == 'Dekalb' & BRAND_GROUP_C == 'Pioneer']
df.rm.d.p <- generate_summary_tables(df.d.p, by = "Prod_RM_Group")

date | week
-- | --
8/1/2023 | week0-3
8/2/2023 | week0-3
8/3/2023 | week0-3
8/4/2023 | week0-3
8/5/2023 | week0-3
8/6/2023 | week0-2
8/7/2023 | week0-2
8/8/2023 | week0-2
8/9/2023 | week0-2
8/10/2023 | week0-2
8/11/2023 | week0-2
8/12/2023 | week0-2
8/13/2023 | week0-1
8/14/2023 | week0-1
8/15/2023 | week0-1
8/16/2023 | week0-1
8/17/2023 | week0-1
8/18/2023 | week0-1
8/19/2023 | week0-1
8/20/2023 | week00
8/21/2023 | week00
8/22/2023 | week00
8/23/2023 | week00
8/24/2023 | week00
8/25/2023 | week00
8/26/2023 | week00
8/27/2023 | week01
8/28/2023 | week01
8/29/2023 | week01
8/30/2023 | week01
8/31/2023 | week01
9/1/2023 | week01
9/2/2023 | week01
9/3/2023 | week02
9/4/2023 | week02
9/5/2023 | week02
9/6/2023 | week02
9/7/2023 | week02
9/8/2023 | week02
9/9/2023 | week02
9/10/2023 | week03
9/11/2023 | week03
9/12/2023 | week03
9/13/2023 | week03
9/14/2023 | week03
9/15/2023 | week03
9/16/2023 | week03
9/17/2023 | week04
9/18/2023 | week04
9/19/2023 | week04
9/20/2023 | week04
9/21/2023 | week04
9/22/2023 | week04
9/23/2023 | week04
9/24/2023 | week05
9/25/2023 | week05
9/26/2023 | week05
9/27/2023 | week05
9/28/2023 | week05
9/29/2023 | week05
9/30/2023 | week05
10/1/2023 | week06
10/2/2023 | week06
10/3/2023 | week06
10/4/2023 | week06
10/5/2023 | week06
10/6/2023 | week06
10/7/2023 | week06
10/8/2023 | week08
10/9/2023 | week08
10/10/2023 | week08
10/11/2023 | week08
10/12/2023 | week08
10/13/2023 | week08
10/14/2023 | week08
10/15/2023 | week09
10/16/2023 | week09
10/17/2023 | week09
10/18/2023 | week09
10/19/2023 | week09
10/20/2023 | week09
10/21/2023 | week09
10/22/2023 | week10
10/23/2023 | week10
10/24/2023 | week10
10/25/2023 | week10
10/26/2023 | week10
10/27/2023 | week10
10/28/2023 | week10
10/29/2023 | week11
10/30/2023 | week11
10/31/2023 | week11
11/1/2023 | week11
11/2/2023 | week11
11/3/2023 | week11
11/4/2023 | week11
11/5/2023 | week12
11/6/2023 | week12
11/7/2023 | week12
11/8/2023 | week12
11/9/2023 | week12
11/10/2023 | week12
11/11/2023 | week12
11/12/2023 | week13
11/13/2023 | week13
11/14/2023 | week13
11/15/2023 | week13
11/16/2023 | week13
11/17/2023 | week13
11/18/2023 | week13
11/19/2023 | week14
11/20/2023 | week14
11/21/2023 | week14
11/22/2023 | week14
11/23/2023 | week14
11/24/2023 | week14
11/25/2023 | week14
11/26/2023 | week15
11/27/2023 | week15
11/28/2023 | week15
11/29/2023 | week15
11/30/2023 | week15
12/1/2023 | week15
12/2/2023 | week15
12/3/2023 | week16
12/4/2023 | week16
12/5/2023 | week16
12/6/2023 | week16
12/7/2023 | week16
12/8/2023 | week16
12/9/2023 | week16
12/10/2023 | week17
12/11/2023 | week17
12/12/2023 | week17
12/13/2023 | week17
12/14/2023 | week17
12/15/2023 | week17
12/16/2023 | week17
12/17/2023 | week18
12/18/2023 | week18
12/19/2023 | week18
12/20/2023 | week18
12/21/2023 | week18
12/22/2023 | week18
12/23/2023 | week18
12/24/2023 | week19
12/25/2023 | week19
12/26/2023 | week19
12/27/2023 | week19
12/28/2023 | week19
12/29/2023 | week19
12/30/2023 | week19
12/31/2023 | week20



</body>

</html>
