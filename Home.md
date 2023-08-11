generate_current_week_filename <- function(bucket = "bay-breeding-np-nadit-635590664227", folder, date_to_week_mapping) {
  # ... [rest of the code remains unchanged]
  
  if(length(key) == 1) {
    return(key)
  } else if (length(key) > 1) {
    # Assuming you want to select the most recent file (based on last modified date) 
    # when multiple files exist for the same week.
    most_recent_file <- list_objects[which.max(list_objects$LastModified[list_objects$Key %in% key]),]$Key
    return(most_recent_file)
  }
  return(key)
}
