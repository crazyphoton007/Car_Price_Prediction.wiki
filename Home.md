available_packages <- available.packages(repos = "https://cran.rstudio.com/")
package_version <- available_packages["aws.s3", "Version"]
print(package_version)
