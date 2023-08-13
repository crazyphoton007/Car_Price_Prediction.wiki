Quitting from lines 583-665 (Corn_Commercial_Report.Rmd) 
Error in generate_current_week_filename(folder = "projects/nabd/commercial_report/corn/corn_H2H_2023_weeklydata/",  : 
  No matching file found for the current weeek

> put_object(file=paste0("outputfiles_2023/commercial_2023/", outfile),
+            bucket = "bay-breeding-np-nadit-635590664227/projects/nabd/commercial_report/corn/outputfiles/commercial_2023", 
+            object = outfile)
List of 6
 $ Code                       : chr "XAmzContentSHA256Mismatch"
 $ Message                    : chr "The provided 'x-amz-content-sha256' header does not match what was computed."
 $ ClientComputedContentSHA256: chr "a69a57c60cd34da56042974b97fa32af869d84bc3a7494f966aa484efb4b6b4e"
 $ S3ComputedContentSHA256    : chr "65c74c15a686187bb6bbf9958f494fc6b80068034a659a9ad44991b08c58f2d2"
 $ RequestId                  : chr "8TWD5A6M4D5MTN7C"
 $ HostId                     : chr "pGAH85Qr1rnU/7lJfz+1RaW5sMJW2OEuW8U3Zl1Zkgj1oROfZepDpHdB/whMnHsgKnmuW3gpUxk="
 - attr(*, "headers")=List of 7
  ..$ x-amz-request-id : chr "8TWD5A6M4D5MTN7C"
  ..$ x-amz-id-2       : chr "pGAH85Qr1rnU/7lJfz+1RaW5sMJW2OEuW8U3Zl1Zkgj1oROfZepDpHdB/whMnHsgKnmuW3gpUxk="
  ..$ content-type     : chr "application/xml"
  ..$ transfer-encoding: chr "chunked"
  ..$ date             : chr "Sun, 13 Aug 2023 05:36:57 GMT"
  ..$ server           : chr "AmazonS3"
  ..$ connection       : chr "close"
  ..- attr(*, "class")= chr [1:2] "insensitive" "list"
 - attr(*, "class")= chr "aws_error"
 - attr(*, "request_canonical")= chr "PUT\n/bay-breeding-np-nadit-635590664227/projects/nabd/commercial_report/corn/outputfiles/commercial_2023/NA_20"| __truncated__
 - attr(*, "request_string_to_sign")= chr "AWS4-HMAC-SHA256\n20230813T053657Z\n20230813/us-east-1/s3/aws4_request\n67e6b55c3496819d377324d4b228c7ea9934d9f"| __truncated__
 - attr(*, "request_signature")= chr "AWS4-HMAC-SHA256 Credential=AKIAZH7BH4ARUALNKQC5/20230813/us-east-1/s3/aws4_request, SignedHeaders=content-leng"| __truncated__
NULL
Error in parse_aws_s3_response(r, Sig, verbose = verbose) : 
  Bad Request (HTTP 400).
> 
> ################################################################################################################################################################
> #generate HTML in a string
> # s <- "mailto:matthew.brandt@monsanto.com"
> # html_string <- paste0("
> # <head>
> #   <title>",Sys.Date()," - Corn Commercial Product Performance Report without Comments","</title>
> # </head>
> # <body>
> #   <h2>2019 Corn Product Performance Report </h2>
> #   <h3>For any questions or comments please contact: </h3> 
> #   <a href=",s,"> Matthew Brandt </a>
> # </body>
> # ")
> # write(html_string, "email.html")