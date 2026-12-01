# Identification of the soil class texture.

Identification of the soil class texture.

## Usage

``` r
t_soil_texture_identifier(clay_percentage, sand_percentage)
```

## Arguments

- clay_percentage:

  Measured clay content (%)

- sand_percentage:

  Measured sand content (%)

## Value

USDA soil class texture.

## Examples

``` r
t_soil_texture_identifier(clay_percentage = 60,
                          sand_percentage = 20)
#> [1] "C"
```
