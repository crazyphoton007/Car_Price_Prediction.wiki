```{r}
# combined region, product rm, product age plot
region_rm_age_plots <- function(df_current_year, df_previous_year = NULL, df_three_years = NULL, current_year_region_title = y, previous_year_region_title = y.previous, three_years_region_title = y.three.years,current_year_rm_title = ym, previous_year_rm_title = ym.previous, three_years_rm_title = ym.three.years, ncols = 2, nrows = 3, years_display = 2) {
  if (years_display == 3) {
    grid.arrange(
    sls_plot(df_current_year$region) + current_year_region_title,
    sls_plot(df_previous_year$region) + previous_year_region_title,
    sls_plot(df_three_years$region) + three_years_region_title + theme(plot.title = element_text(size = 25, face = "bold")),
    mat_plot(df_current_year$RM) + current_year_rm_title,
    mat_plot(df_previous_year$RM) + previous_year_rm_title,
    mat_plot(df_three_years$RM) + three_years_rm_title + theme(plot.title = element_text(size = 25, face = "bold")),
    age_plot(df_current_year$age),
    nrow = nrows,
    ncol = ncols
  )
  } else if (years_display == 2) {
    grid.arrange(
    sls_plot(df_current_year$region) + current_year_region_title,
    sls_plot(df_previous_year$region) + previous_year_region_title,
    mat_plot(df_current_year$RM) + current_year_rm_title,
    mat_plot(df_previous_year$RM) + previous_year_rm_title,
    age_plot(df_current_year$age),
    nrow = nrows,
    ncol = ncols
  )
  } else if (years_display == 1) {
    grid.arrange(
      sls_plot(df_current_year$region) + current_year_region_title,
      mat_plot(df_current_year$RM) + current_year_rm_title,
      age_plot(df_current_year$age),
      nrow = nrows,
      ncol = ncols
    )
  } else {
    stop("years_display must in 1 or 2 or 3")
  }
  
}

# combined sales region, product rm, product age plot
region_rm_age_tables <- function(df_current_year, df_previous_year = NULL, df_three_years = NULL, current_year = 2023, previous_year = 2022, three_years = "2020-2023", years_display = 2) 
  {
  if (years_display == 3) {
    list(region_current = sls_table(df_current_year$region, current_year),
  rm_current = mat_table(df_current_year$RM, current_year),
  region_previous = sls_table(df_previous_year$region, previous_year),
  rm_previous = mat_table(df_previous_year$RM, previous_year),
  region_three_years = sls_table(df_three_years$region, three_years),
  rm_three_years = mat_table(df_three_years$RM, three_years),
  age_current = age_table(df_current_year$age))
  }
  else if (years_display == 2) {
    list(region_current = sls_table(df_current_year$region, current_year),
  rm_current = mat_table(df_current_year$RM, current_year),
  region_previous = sls_table(df_previous_year$region, previous_year),
  rm_previous = mat_table(df_previous_year$RM, previous_year),
  age_current = age_table(df_current_year$age))
  } else if (years_display == 1) {
    list(
      region_current = sls_table(df_current_year$region, current_year),
      rm_current = mat_table(df_current_year$RM, current_year),
      age_current = age_table(df_current_year$age)
    )
  } else {
    stop("years_display must be in 1 or 2 or 3")
  }
  } 


```