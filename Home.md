> data(mtcars)
> mtcars %>%
+ group_by(cy1) %>%
+ summarize(mean_mpg = mean(mpg))
Error in `group_by()`:
! Must group by variables found in `.data`.
✖ Column `cy1` is not found.
Run `rlang::last_error()` to see where the error occurred.