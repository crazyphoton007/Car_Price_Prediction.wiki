Error in vapply(values, function(x) dbQuoteLiteral(conn, x), character(1)) : 
  values must be length 1,
 but FUN(X[[3]]) result is length 2

in `bq_job_wait()`:
! Job 'bcs-breeding-datasets.job_7l3dsKUCGgdxggrn8pX26pFBAhOS.US' failed
✖ No matching signature for operator > for argument types: NUMERIC, STRING. Supported signature: ANY > ANY at [68:5] [invalidQuery]
Run `rlang::last_trace()` to see where the error occurred.
Warning message:
In class(obj) <- c("scalar", class(obj)) :
  Setting class(x) to multiple strings ("scalar", "SQL", ...); result will no longer be an S4 object