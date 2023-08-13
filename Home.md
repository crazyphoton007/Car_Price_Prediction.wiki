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
this_week <- this_week[1, 2]
print(this_week)


This is the data in CSV file 'corn_date_to_week_mapping.csv'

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
8/20/2023 | week0-0
8/21/2023 | week00
8/22/2023 | week00
8/23/2023 | week00
8/24/2023 | week00
8/25/2023 | week00
8/26/2023 | week00
8/27/2023 | week0-3
8/28/2023 | week0-3
8/29/2023 | week0-3
8/30/2023 | week0-3
8/31/2023 | week0-3
9/1/2023 | week0-3
9/2/2023 | week0-3
9/3/2023 | week0-3
9/4/2023 | week0-2
9/5/2023 | week0-2
9/6/2023 | week0-2
9/7/2023 | week0-2
9/8/2023 | week0-2
9/9/2023 | week0-2
9/10/2023 | week0-2
9/11/2023 | week0-1
9/12/2023 | week0-1
9/13/2023 | week0-1
9/14/2023 | week0-1
9/15/2023 | week0-1
9/16/2023 | week0-1
9/17/2023 | week0-1
9/18/2023 | week00
9/19/2023 | week00
9/20/2023 | week00
9/21/2023 | week00
9/22/2023 | week00
9/23/2023 | week00
9/24/2023 | week00
9/25/2023 | week01
9/26/2023 | week01
9/27/2023 | week01
9/28/2023 | week01
9/29/2023 | week01
9/30/2023 | week01
10/1/2023 | week01
10/2/2023 | week02
10/3/2023 | week02
10/4/2023 | week02
10/5/2023 | week02
10/6/2023 | week02
10/7/2023 | week02
10/8/2023 | week02
10/9/2023 | week03
10/10/2023 | week03
10/11/2023 | week03
10/12/2023 | week03
10/13/2023 | week03
10/14/2023 | week03
10/15/2023 | week03
10/16/2023 | week04
10/17/2023 | week04
10/18/2023 | week04
10/19/2023 | week04
10/20/2023 | week04
10/21/2023 | week04
10/22/2023 | week04
10/23/2023 | week05
10/24/2023 | week05
10/25/2023 | week05
10/26/2023 | week05
10/27/2023 | week05
10/28/2023 | week05
10/29/2023 | week05
10/30/2023 | week06
10/31/2023 | week06
11/1/2023 | week06
11/2/2023 | week06
11/3/2023 | week06
11/4/2023 | week06
11/5/2023 | week06
11/6/2023 | week07
11/7/2023 | week07
11/8/2023 | week07
11/9/2023 | week07
11/10/2023 | week07
11/11/2023 | week07
11/12/2023 | week07
11/13/2023 | week08
11/14/2023 | week08
11/15/2023 | week08
11/16/2023 | week08
11/17/2023 | week08
11/18/2023 | week08
11/19/2023 | week08
11/20/2023 | week09
11/21/2023 | week09
11/22/2023 | week09
11/23/2023 | week09
11/24/2023 | week09
11/25/2023 | week09
11/26/2023 | week09
11/27/2023 | week10
11/28/2023 | week10
11/29/2023 | week10
11/30/2023 | week10
12/1/2023 | week10
12/2/2023 | week10
12/3/2023 | week10
12/4/2023 | week11
12/5/2023 | week11
12/6/2023 | week11
12/7/2023 | week11
12/8/2023 | week11
12/9/2023 | week11
12/10/2023 | week11
12/11/2023 | week12
12/12/2023 | week12
12/13/2023 | week12
12/14/2023 | week12
12/15/2023 | week12
12/16/2023 | week12
12/17/2023 | week12
12/18/2023 | week13
12/19/2023 | week13
12/20/2023 | week13
12/21/2023 | week13
12/22/2023 | week13
12/23/2023 | week13
12/24/2023 | week13
12/25/2023 | week14
12/26/2023 | week14
12/27/2023 | week14
12/28/2023 | week14
12/29/2023 | week14
12/30/2023 | week14
12/31/2023 | week14



</body>

</html>
