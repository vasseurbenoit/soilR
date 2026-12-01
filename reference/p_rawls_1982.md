# Calculation of the saturation, field capacity and permanent wilting point characteristic humidity.

This pedotransfert function comes from Rawls et al (1982), Estimation of
Soil Water Properties. Parameters used come from table 3 for a metric
potential (bars) of -0.04, -0.33 and -15.0 for humidity at saturation,
field capacity and permanent wilting point, respectively. For each of
these metric potential (bars), the equation with the highest correlation
coefficient were chosen.

## Usage

``` r
p_rawls_1982(
  clay_percentage,
  sand_percentage,
  organic_carbon_percentage,
  bulk_density_g_cm3
)
```

## Arguments

- clay_percentage:

  Clay percentage.

- sand_percentage:

  Sand percentage.

- organic_carbon_percentage:

  Organic carbon percentage.

- bulk_density_g_cm3:

  Bulk density (g/cm3)

## Value

List with humidity at permanent_wilting_point, field_capacity and at
saturation expressed in cm3/cm3.

## Examples

``` r
p_rawls_1982(clay_percentage = 20,
             sand_percentage = 20,
             organic_carbon_percentage = 2,
             bulk_density_g_cm3 = 1.5)
#> $humidity_permanent_wilting_point_cm3_cm3
#> [1] 0.180352
#> 
#> $humidity_field_capacity_cm3_cm3
#> [1] 0.392456
#> 
#> $humidity_saturation_cm3_cm3
#> [1] 0.5347321
#> 
```
