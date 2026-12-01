# Recommendation of phosphate application in KY, USA.

Based on the reference values of AGR1 guidelines issued by the
University of Kentucky, phosphate fertilizer rates can be calculated for
corn and soybean.

## Usage

``` r
agr_1_phosphate(p, crop)
```

## Arguments

- p:

  Phosphorous soil test result (lb/acre).

- crop:

  `corn` or `soybean`

## Value

Amount of P2O5 (lb/ac) to apply.

## Examples

``` r
agr_1_phosphate(p = 6, crop = "corn")
#> [1] 120

agr_1_phosphate(p = 6, crop = "soybean")
#> [1] 110
```
