> print((this_week))
[1] NA

> print(head(date_to_week_mapping))
      date    week
1 8/1/2023 week0-3
2 8/2/2023 week0-3
3 8/3/2023 week0-3
4 8/4/2023 week0-3
5 8/5/2023 week0-3
6 8/6/2023 week0-2

> today_date <- format(Sys.time(), "%m/%d/%Y")
> print(today_date)
[1] "08/12/2023"
> print(head(date_to_week_mapping),20)
      date    week
1 8/1/2023 week0-3
2 8/2/2023 week0-3
3 8/3/2023 week0-3
4 8/4/2023 week0-3
5 8/5/2023 week0-3
6 8/6/2023 week0-2

> print((date_to_week_mapping),20)
          date    week
1     8/1/2023 week0-3
2     8/2/2023 week0-3
3     8/3/2023 week0-3
4     8/4/2023 week0-3
5     8/5/2023 week0-3
6     8/6/2023 week0-2
7     8/7/2023 week0-2
8     8/8/2023 week0-2
9     8/9/2023 week0-2
10   8/10/2023 week0-2
11   8/11/2023 week0-2
12   8/12/2023 week0-2
13   8/13/2023 week0-1
14   8/14/2023 week0-1
15   8/15/2023 week0-1
16   8/16/2023 week0-1
17   8/17/2023 week0-1
18   8/18/2023 week0-1
19   8/19/2023 week0-1
20   8/20/2023 week0-0
21   8/21/2023  week00
22   8/22/2023  week00
23   8/23/2023  week00
24   8/24/2023  week00
25   8/25/2023  week00
26   8/26/2023  week00
27   8/27/2023 week0-3
28   8/28/2023 week0-3
29   8/29/2023 week0-3
30   8/30/2023 week0-3
31   8/31/2023 week0-3
32    9/1/2023 week0-3
33    9/2/2023 week0-3
34    9/3/2023 week0-3
35    9/4/2023 week0-2
36    9/5/2023 week0-2
37    9/6/2023 week0-2
38    9/7/2023 week0-2
39    9/8/2023 week0-2
40    9/9/2023 week0-2
41   9/10/2023 week0-2
42   9/11/2023 week0-1
43   9/12/2023 week0-1
44   9/13/2023 week0-1
45   9/14/2023 week0-1
46   9/15/2023 week0-1
47   9/16/2023 week0-1
48   9/17/2023 week0-1
49   9/18/2023  week00
50   9/19/2023  week00
51   9/20/2023  week00
52   9/21/2023  week00
53   9/22/2023  week00
54   9/23/2023  week00
55   9/24/2023  week00
56   9/25/2023  week01
57   9/26/2023  week01
58   9/27/2023  week01
59   9/28/2023  week01
60   9/29/2023  week01
61   9/30/2023  week01
62   10/1/2023  week01
63   10/2/2023  week02
64   10/3/2023  week02
65   10/4/2023  week02
66   10/5/2023  week02
67   10/6/2023  week02
68   10/7/2023  week02
69   10/8/2023  week02
70   10/9/2023  week03
71  10/10/2023  week03
72  10/11/2023  week03
73  10/12/2023  week03
74  10/13/2023  week03
75  10/14/2023  week03
76  10/15/2023  week03
77  10/16/2023  week04
78  10/17/2023  week04
79  10/18/2023  week04
80  10/19/2023  week04
81  10/20/2023  week04
82  10/21/2023  week04
83  10/22/2023  week04
84  10/23/2023  week05
85  10/24/2023  week05
86  10/25/2023  week05
87  10/26/2023  week05
88  10/27/2023  week05
89  10/28/2023  week05
90  10/29/2023  week05
91  10/30/2023  week06
92  10/31/2023  week06
93   11/1/2023  week06
94   11/2/2023  week06
95   11/3/2023  week06
96   11/4/2023  week06
97   11/5/2023  week06
98   11/6/2023  week07
99   11/7/2023  week07
100  11/8/2023  week07
101  11/9/2023  week07
102 11/10/2023  week07
103 11/11/2023  week07
104 11/12/2023  week07
105 11/13/2023  week08
106 11/14/2023  week08
107 11/15/2023  week08
108 11/16/2023  week08
109 11/17/2023  week08
110 11/18/2023  week08
111 11/19/2023  week08
112 11/20/2023  week09
113 11/21/2023  week09
114 11/22/2023  week09
115 11/23/2023  week09
116 11/24/2023  week09
117 11/25/2023  week09
118 11/26/2023  week09
119 11/27/2023  week10
120 11/28/2023  week10
121 11/29/2023  week10
122 11/30/2023  week10
123  12/1/2023  week10
124  12/2/2023  week10
125  12/3/2023  week10
126  12/4/2023  week11
127  12/5/2023  week11
128  12/6/2023  week11
129  12/7/2023  week11
130  12/8/2023  week11
131  12/9/2023  week11
132 12/10/2023  week11
133 12/11/2023  week12
134 12/12/2023  week12
135 12/13/2023  week12
136 12/14/2023  week12
137 12/15/2023  week12
138 12/16/2023  week12
139 12/17/2023  week12
140 12/18/2023  week13
141 12/19/2023  week13
142 12/20/2023  week13
143 12/21/2023  week13
144 12/22/2023  week13
145 12/23/2023  week13
146 12/24/2023  week13
147 12/25/2023  week14
148 12/26/2023  week14
149 12/27/2023  week14
150 12/28/2023  week14
151 12/29/2023  week14
152 12/30/2023  week14
153 12/31/2023  week14


> this_week <- date_to_week_mapping %>% 
+     filter(date == today_date)
> print(this_week)
[1] date week
<0 rows> (or 0-length row.names)
> str(date_to_week_mapping)
'data.frame':	153 obs. of  2 variables:
 $ date: chr  "8/1/2023" "8/2/2023" "8/3/2023" "8/4/2023" ...
 $ week: chr  "week0-3" "week0-3" "week0-3" "week0-3" ...
> date_to_week_mapping$date <- as.character(date_to_week_mapping$date)
> this_week <- date_to_week_mapping %>% 
+     filter(date == "08/13/2023")
> print(this_week)
[1] date week
<0 rows> (or 0-length row.names)

