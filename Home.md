# Update the crop_v variable to include all five crops
crop_v <- c("Corn", "Soybean", "Cotton", "Wheat", "Canola")

# Create a vector containing both 2022 and 2023
crop_years <- c(2022, 2023)

# Fetch data for both years
for (curr_year in crop_years) {
  # Update the planting_year condition in the query to be >= 2022 and include all five crops
  entry_query <- sqlInterpolate(ANSI(), entry_sql, 
                                crop = SQL(paste("'", crop_v, "'", sep = "", collapse = ",")), 
                                country = SQL(interpolated_country),
                                planting_year = curr_year,
                                questioncode = SQL(interpolated_questioncode),
                                crop_upper = SQL(interpolated_crop_upper)
  )
  
  # Fetch the data from BigQuery
  entry_dt_0 <- bq_table_download(bq_dataset_query(
    "bcs-breeding-datasets.velocity",
    entry_query,
    destination_table = NULL,
    billing = NULL,
    quiet = NA
  ),
  bigint = "integer64"
  )
  
  # Merge and process the data to get the final data frame 'entry_dt_trait'
  entry_dt_1 <- merge(merge(merge(entry_dt_0, my_ref[c == 'stage', ][, .(k, stage = v, stage_lev = r)], by.x = c('crop_material_stage'), by.y = c('k'), all.x = TRUE),
                            my_ref[c == 'regional_hub', ][, .(k, region = v, region_lev = r)], by.x = c('regional_hub'), by.y = c('k'), all.x = TRUE),
                      my_ref[c == 'answermethod', ][, .(k, answermethod_code = v, answermethod_lev = r)], by.x = c('answermethod'), by.y = c('k'), all.x = TRUE
  )[
  ][ea_isdeactivated == 'false' | ea_isdeactivated == 'False' | is.na(ea_isdeactivated), 
  ][order(planting_year, plot_id, questioncode, product_name, brand_name, answermethod_lev, -value)
  ][, .(r = 1:.N, t = .N), 
  .(planting_year, field_name, homesite_name, county, state, county, regional_hub,
    questioncode, value, product_name, brand_name, plot_id)
  ][
  ][r == 1, ]
  
  # Merge and process the trait data
  entry_dt_trait_0 <- entry_dt_1[
  ][, in_use := ifelse((crops == 'Cotton'), 
                        ifelse((substr(set_name, 1, 3) == 'NTB'), 
                               ifelse(!(stage == 'CM'), 1, 
                                      ifelse((stage == 'CM') & (substr(product_name, 1, 2) == 'DP'), 1, 0)),
                               0),
                        1), 
  ][in_use == 1, 
    ][, in_use := NULL
  ][, .(cnt_trait = .N, multi_trait = paste0(value, collapse = ","), v_trait = round(mean(as.numeric(value), na.rm = TRUE), 2)), 
  .(regional_hub, crop_material_stage, cms, crops, maturity, organization, season, country, planting_year,
    owners, state, county, field_name, homesite_name, questioncode, unit, product_name, brand_name, prod_type,
    product_rm, stack_abbreviation, stack_description, stage, stage_lev, region, region_lev)
  ][!is.na(product_name), 
  ][prod_type == 'Commercial', 
  ]
  
  # Write the updated data to a file
  trait_file <- paste0('velocity_product_performance_detail_', curr_year, '.txt')
  fwrite(entry_dt_trait_0, paste0(app_dir, '/', trait_file), sep = "\t")
  
  # Upload the file to S3
  put_latest(trait_file, app_dir)
}
