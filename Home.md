library(dplyr)
library(knitr)
library(kableExtra)

# Assuming df_common_checks_rm70_85_table is the starting data frame

# Combining same RM values and arranging BASE_PEDIGREE_REBUILD_C alphabetically
df_common_checks_rm70_85_combined <- df_common_checks_rm70_85_table %>%
  group_by(MARKET) %>%
  summarise(BASE_PEDIGREE_REBUILD_C = toString(sort(unique(BASE_PEDIGREE_REBUILD_C)))) %>%
  ungroup()

# Check if the resulting table is empty, and print or create a table accordingly
if (nrow(df_common_checks_rm70_85_combined) == 0) {
  print(paste("No product information of common checks available for", paste(c("RM070", "RM075", "RM080", "RM085"), collapse = ", ")))
} else {
  kable(df_common_checks_rm70_85_combined, caption = "List of RM70-85 Products as Common Checks", booktabs = TRUE, longtable = T, align = 'c') %>%
    column_spec(1, bold = T) %>% 
    column_spec(2, width = "2cm") %>%
    collapse_rows(columns = 1, latex_hline = "major", valign = "top") %>%
    kable_styling(bootstrap_options = c("striped"), position = "center", latex_options = "repeat_header")
}
