RUN echo "ubuntu ALL=NOPASSWD: ALL" >> /etc/sudoers

RUN sudo apt-get update && \
    sudo apt-get install build-essential -y

RUN R --no-save -e "install.packages(c('ggpubr', 'kableExtra', 'tinytex', 'devtools'))"

RUN R --no-save -e "devtools::install_github('cvarrichio/rowr')"
