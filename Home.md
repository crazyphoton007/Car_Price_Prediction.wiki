options(repos = structure(c(CRAN = "https://cloud.r-project.org")))

install.packages("rsconnect", repos = "https://cran.r-project.org")


ERROR: dependency ‘lifecycle’ is not available for package ‘rsconnect’
* removing ‘/usr/local/lib/R/site-library/rsconnect’


'check_dots_empty' is not an exported object from 'nam

Directories containing deployable R content with manifest.json files could not be found in the branch provided. Click "Back" to try selecting another branch.

You can make git repository subdirectories deployable using rsconnect::writeManifest(). See the [Posit Connect User Guide ](https://rsconnect-prod.science-at-scale.io/__docs__/user/git-backed/)for more information.

******************

> install.packages("rsconnect")
Installing package into ‘/usr/local/lib/R/site-library’
(as ‘lib’ is unspecified)
also installing the dependencies ‘cli’, ‘lifecycle’, ‘rlang’

trying URL 'https://cran.rstudio.com/src/contrib/cli_3.6.1.tar.gz'
Content type 'application/x-gzip' length 567293 bytes (553 KB)
==================================================
downloaded 553 KB

trying URL 'https://cran.rstudio.com/src/contrib/lifecycle_1.0.3.tar.gz'
Content type 'application/x-gzip' length 106854 bytes (104 KB)
==================================================
downloaded 104 KB

trying URL 'https://cran.rstudio.com/src/contrib/rlang_1.1.1.tar.gz'
Content type 'application/x-gzip' length 762533 bytes (744 KB)
==================================================
downloaded 744 KB

trying URL 'https://cran.rstudio.com/src/contrib/rsconnect_1.0.0.tar.gz'
Content type 'application/x-gzip' length 457247 bytes (446 KB)
==================================================
downloaded 446 KB

* installing *source* package ‘cli’ ...
** package ‘cli’ successfully unpacked and MD5 sums checked
mv: cannot move '/usr/local/lib/R/site-library/cli' to '/usr/local/lib/R/site-library/00LOCK-cli/cli': Permission denied
Warning in file.copy(f, instdir, TRUE) :
  problem copying ./NAMESPACE to /usr/local/lib/R/site-library/cli/NAMESPACE: Permission denied
Warning in file.copy(f, instdir, TRUE) :
  problem copying ./LICENSE to /usr/local/lib/R/site-library/cli/LICENSE: Permission denied
Warning in file.copy(f, instdir, TRUE) :
  problem copying ./NEWS.md to /usr/local/lib/R/site-library/cli/NEWS.md: Permission denied
Warning in file(file, if (append) "a" else "w") :
  cannot open file '/usr/local/lib/R/site-library/cli/DESCRIPTION': Permission denied
Error in file(file, if (append) "a" else "w") : 
  cannot open the connection
ERROR: installing package DESCRIPTION failed for package ‘cli’
* removing ‘/usr/local/lib/R/site-library/cli’
Warning in install.packages :
  installation of package ‘cli’ had non-zero exit status
* installing *source* package ‘rlang’ ...
** package ‘rlang’ successfully unpacked and MD5 sums checked
mv: cannot move '/usr/local/lib/R/site-library/rlang' to '/usr/local/lib/R/site-library/00LOCK-rlang/rlang': Permission denied
Warning in file.copy(f, instdir, TRUE) :
  problem copying ./NAMESPACE to /usr/local/lib/R/site-library/rlang/NAMESPACE: Permission denied
Warning in file.copy(f, instdir, TRUE) :
  problem copying ./LICENSE to /usr/local/lib/R/site-library/rlang/LICENSE: Permission denied
Warning in file.copy(f, instdir, TRUE) :
  problem copying ./NEWS.md to /usr/local/lib/R/site-library/rlang/NEWS.md: Permission denied
Warning in file(file, if (append) "a" else "w") :
  cannot open file '/usr/local/lib/R/site-library/rlang/DESCRIPTION': Permission denied
Error in file(file, if (append) "a" else "w") : 
  cannot open the connection
ERROR: installing package DESCRIPTION failed for package ‘rlang’
* removing ‘/usr/local/lib/R/site-library/rlang’
Warning in install.packages :
  installation of package ‘rlang’ had non-zero exit status
* installing *source* package ‘lifecycle’ ...
** package ‘lifecycle’ successfully unpacked and MD5 sums checked
** R
** inst
** byte-compile and prepare package for lazy loading
Error in loadNamespace(i, c(lib.loc, .libPaths()), versionCheck = vI[[i]]) : 
  namespace ‘rlang’ 0.4.11 is being loaded, but >= 1.0.6 is required
ERROR: lazy loading failed for package ‘lifecycle’
* removing ‘/usr/local/lib/R/site-library/lifecycle’
Warning in install.packages :
  installation of package ‘lifecycle’ had non-zero exit status
ERROR: dependency ‘lifecycle’ is not available for package ‘rsconnect’
* removing ‘/usr/local/lib/R/site-library/rsconnect’
Warning in install.packages :
  installation of package ‘rsconnect’ had non-zero exit status

The downloaded source packages are in
	‘/tmp/Rtmp9BR2pm/downloaded_packages’