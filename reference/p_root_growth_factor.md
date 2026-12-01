# Calculation of root growth factor

The method to calculated root growth factor comes from the DSSAT
documentation (DSSAT45 Volume 2)

## Usage

``` r
p_root_growth_factor(center_of_layer)
```

## Arguments

- center_of_layer:

  Center of the layer (cm)

## Value

root growth factor (-)

## Examples

``` r
p_root_growth_factor(center_of_layer = 5)
#> [1] 1
p_root_growth_factor(center_of_layer = 50)
#> [1] 0.3678794
```
