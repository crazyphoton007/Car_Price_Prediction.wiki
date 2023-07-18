options(repos = structure(c(CRAN = "https://cloud.r-project.org")))

install.packages("rsconnect", repos = "https://cran.r-project.org")


ERROR: dependency ‘lifecycle’ is not available for package ‘rsconnect’
* removing ‘/usr/local/lib/R/site-library/rsconnect’


'check_dots_empty' is not an exported object from 'nam

Directories containing deployable R content with manifest.json files could not be found in the branch provided. Click "Back" to try selecting another branch.

You can make git repository subdirectories deployable using rsconnect::writeManifest(). See the [Posit Connect User Guide ](https://rsconnect-prod.science-at-scale.io/__docs__/user/git-backed/)for more information.