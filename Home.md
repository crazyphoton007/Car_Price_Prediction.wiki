TinyTeX installed to /home/ubuntu/.TinyTeX
You may have to restart your system after installing TinyTeX to make sure ~/bin appears in your PATH variable (https://github.com/yihui/tinytex/issues/16).
Warning message:
Detected an existing tlmgr at /home/ubuntu/bin/tlmgr. It seems TeX Live has been installed (check tinytex::tinytex_root()). You are recommended to uninstall it, although TinyTeX should work well alongside another LaTeX distribution if a LaTeX document is compiled through tinytex::latexmk(). 
> library(ellipsis)
> options(rlib_downstream_check = FALSE)
> library(rsconnect)
Error in library(rsconnect) : there is no package called ‘rsconnect’
