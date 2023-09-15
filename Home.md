RUN echo "ubuntu" ALL=NOPASSWD: ALL" >> /etc/sudoers

RUN sudo apt-get update

RUN sudo apt-get install build-essential -y
RUN R --no-save -e "install.packages(c('ggpubr'))"
RUN R --no-save -e "install.packages(c('kableExtra'))"
RUN R --no-save -e "install.packages(c('tinytex'))"
RUN R --no-save -e "install_github('cvarrichio/rowr')"