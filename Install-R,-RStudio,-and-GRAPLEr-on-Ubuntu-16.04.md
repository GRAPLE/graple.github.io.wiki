**Note:** Tested with *R version 3.4.1 (2017-06-30)*, *RStudio 1.0.153 - Ubuntu 16.04+/Debian 9+* on *Ubuntu 16.04.2 Desktop*
# R
## Install R
[How To Install R on Ubuntu 16.04](https://www.digitalocean.com/community/tutorials/how-to-install-r-on-ubuntu-16-04-2)

# RStudio
## Download RStudio
```
https://www.rstudio.com/products/rstudio/download2/
```
## Install RStudio
Install it using Ubuntu Software by double clicking the .deb package.

# GRAPLEr
## Install glmtools
On Terminal:
```
sudo apt update && sudo apt- install r-cran-ncdf4
```
On R:
```
install.packages('glmtools', repos=c('http://cran.rstudio.com', 'http://owi.usgs.gov/R'))
library(glmtools)
library(GLMr)
```
## Install GRAPLEr
On Terminal:
```
sudo apt update && sudo apt install libcurl4-openssl-dev libssl-dev
```
On R:
```
install.packages("httr")
install.packages("RCurl")
install.packages("jsonlite")
install.packages("devtools")
library("devtools")
devtools::install_github("GRAPLE/GRAPLEr")
```