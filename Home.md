rsconnect::writeManifest()
File information for /home/ubuntu/.ipython/profile_default/ipython_notebook_config.py is not available; listing as a normal file.
Error in enforceBundleLimits(appDir, files$totalSize, length(files$contents)) : 
  The directory /home/ubuntu cannot be deployed because it contains too many files (the maximum number of files is 10000). Remove some files or adjust the rsconnect.max.bundle.files option.


options(rsconnect.max.bundle.files = 15000)  # Set maximum bundle files to 15,000

<html>
<body>
<!--StartFragment-->

rsconnect::writeManifest() Warning: unable to access index for repository https://cran.us.r-project.org/src/contrib:   cannot open URL 'https://cran.us.r-project.org/src/contrib/PACKAGES' Warning: unable to access index for repository https://cran.us.r-project.org/src/contrib:   cannot open URL 'https://cran.us.r-project.org/src/contrib/PACKAGES' Warning:  * May be unable to deploy package dependency 'DBI'; could not   determine a repository URL for the source 'CRAN'.  * May be unable to deploy package dependency 'DT'; could not   determine a repository URL for the source 'CRAN'.  * May be unable to deploy package dependency 'MASS'; could not   determine a repository URL for the source 'CRAN'.  * May be unable to deploy package dependency 'Matrix'; could not   determine a repository URL for the source 'CRAN'.  * May be unable to deploy package dependency 'R6'; could not   determine a repository URL for the source 'CRAN'.  * May be unable to deploy package dependency 'RColorBrewer'; could   not determine a repository URL for the source 'CRAN'.  * May be unable to deploy package dependency 'Rcpp'; could not   determine a repository URL for the source 'CRAN'.  * May be unable to deploy package dependency 'askpass'; could not   determine a repository URL for the source 'CRAN'.  * May be unable to deploy package dependency 'assertthat'; coul [... truncated]
--
 
> | >
>

<!--EndFragment-->
</body>
</html>
