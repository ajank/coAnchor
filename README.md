
<!-- README.md is generated from README.Rmd. Please edit that file -->

# coAnchor

<!-- badges: start -->

[![GitHub
issues](https://img.shields.io/github/issues/ajank/coAnchor)](https://github.com/ajank/coAnchor/issues)
[![GitHub
pulls](https://img.shields.io/github/issues-pr/ajank/coAnchor)](https://github.com/ajank/coAnchor/pulls)
<!-- badges: end -->

The goal of `coAnchor` is to quantify the co-accessibility of regions
forming chromatin loops, using single-cell ATAC-seq data. For a given
loop, read counts from the two anchors and the rest of the genome are
modeled as a generalized Dirichlet-multinomial distribution, whose
latent category probabilities represent chromatin accessibilities and
accommodate both positive and negative correlation between the two
anchors. The package includes functions to fit these distributions and
generalized linear models, plot the results, and estimate correlations
between anchor accessibilities.

## Installation instructions

Get the latest stable `R` release from
[CRAN](http://cran.r-project.org/). Then install `coAnchor` along with
the required [Bioconductor](http://bioconductor.org/) packages using the
following code:

``` r
if (!requireNamespace("BiocManager", quietly = TRUE)) {
    install.packages("BiocManager")
}

BiocManager::install("ajank/coAnchor")
```

## Citation

Below is the citation output from using `citation('coAnchor')` in R.

``` r
print(citation('coAnchor'), bibtex = TRUE)
#> To cite package 'coAnchor' in publications use:
#> 
#>   Czapiewska M, Jankowski A (2026). _coAnchor: Co-accessibility and
#>   Correlation of Chromatin Loop Anchors_. R package version 0.99.0,
#>   <https://github.com/ajank/coAnchor>.
#> 
#> A BibTeX entry for LaTeX users is
#> 
#>   @Manual{,
#>     title = {coAnchor: Co-accessibility and Correlation of Chromatin Loop Anchors},
#>     author = {Magdalena Czapiewska and Aleksander Jankowski},
#>     year = {2026},
#>     note = {R package version 0.99.0},
#>     url = {https://github.com/ajank/coAnchor},
#>   }
```

The development of `coAnchor` was only made possible thanks to many
other R package authors. In particular, consider citing
*[MGLM](https://CRAN.R-project.org/package=MGLM)*.

## Code of Conduct

Please note that the `coAnchor` project is released with a [Contributor
Code of Conduct](http://bioconductor.org/about/code-of-conduct/). By
contributing to this project, you agree to abide by its terms.
