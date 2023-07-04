Some features in stackgbm rely on certain R packages which may require specific system configurations to install from source. To make the build process robust, these dependencies have been configured as runtime dependencies. Here are some instructions for installing such dependencies to enable the features in stackgbm.

## Install xgboost

Install from CRAN.

## Install lightgbm

Install from CRAN.

## Install catboost

For Mac computers with Apple silicon:

```r
remotes::install_url(
  "https://github.com/catboost/catboost/releases/download/v1.2/catboost-R-Darwin-1.2.tgz",
  INSTALL_opts = c("--no-multiarch", "--no-test-load", "--no-staged-install")
)
```

The URL can be retrieved from [catboost releases](https://github.com/catboost/catboost/releases).