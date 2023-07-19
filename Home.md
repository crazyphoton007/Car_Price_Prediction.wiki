rsconnect::writeManifest()
File information for /home/ubuntu/.ipython/profile_default/ipython_notebook_config.py is not available; listing as a normal file.
Error in enforceBundleLimits(appDir, files$totalSize, length(files$contents)) : 
  The directory /home/ubuntu cannot be deployed because it contains too many files (the maximum number of files is 10000). Remove some files or adjust the rsconnect.max.bundle.files option.


options(rsconnect.max.bundle.files = 15000)  # Set maximum bundle files to 15,000
