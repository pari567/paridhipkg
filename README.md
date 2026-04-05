
<!-- README.md is generated from README.Rmd. Please edit that file -->

# paridhipkg

`paridhipkg` is a toy R package created for an individual packaging
assignment. It provides a simple helper function for splitting a single
string into parts.

## Installation

You can install the development version of `paridhipkg` from GitHub
with:

``` r
# install.packages("devtools")
devtools::install_github("pari567/paridhipkg")
```

## Example

``` r
library(paridhipkg)

x <- "alfa,bravo,charlie,delta"

str_split_one(x, pattern = ",")
#> [1] "alfa"    "bravo"   "charlie" "delta"
str_split_one(x, pattern = ",", n = 2)
#> [1] "alfa"                "bravo,charlie,delta"
```
