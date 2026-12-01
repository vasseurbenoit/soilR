# Recommendation of potash application in KY, USA.

Based on the reference values of AGR1 guidelines issued by the
University of Kentucky, potash fertilizer rates can be calculated for
corn and soybean.

## Usage

``` r
agr_1_potash(k, crop)
```

## Arguments

- k:

  Potash soil test result (lb/acre).

- crop:

  `corn` or `soybean`

## Value

Amount of K2O (lb/ac) to apply.

## Examples

``` r
agr_1_potash(k = 20, crop = "corn")
#> [1] 120

agr_1_potash(k = 20, crop = "soybean")
#> [1] 150
```
