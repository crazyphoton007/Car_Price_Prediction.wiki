if ("2023" %in% unique(dataframe$YEAR)) {
      avg_moisture_delta <- mean(dataframe[dataframe$YEAR == "2023", "MST_DIFF"], na.rm = TRUE) %>% round(1)
      dataframe[dataframe$SR_Name == "Grand Total", "moisture_delta"] <- avg_moisture_delta
    }