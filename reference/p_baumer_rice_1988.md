# Calculation of the porosity.

The particle density is adjusted to take into account Soil Organic
Matter within this function.

The function coded here is: porosity = 1 - BD/rho with BD the bulk
density (g/cm3) and rho the particle density (g/cm3).

## Usage

``` r
p_baumer_rice_1988(bulk_density_g_cm3, organic_carbon_percentage)
```

## Arguments

- bulk_density_g_cm3:

  Bulk density (g/cm3).

- organic_carbon_percentage:

  Organic carbon percentage.

## Value

Porosity

## Examples

``` r
p_baumer_rice_1988(bulk_density_g_cm3 = 1.5,
                   organic_carbon_percentage = 2)
#> [1] 0.4137969
```
