# Calculation of the saturation characteristic humidity.

Calculation of the saturation characteristic humidity.

## Usage

``` r
p_dalgliesh_foale_1998(soil_texture_class_usda, porosity)
```

## Arguments

- soil_texture_class_usda:

  Soil textural class as defined in the USDA texture triangle.

  - C: clay

  - SIC: silty clay

  - SC: sandy clay

  - CL: clay loam

  - SICL: silty clay loam

  - SCL: sandy clay loam

  - L: loam

  - SIL: silt loam

  - SL: sandy loam

  - SI: silt

  - LS: loamy sand

  - S: sand

- porosity:

  Porosity.

## Value

Humidity at saturation expressed in cm3/cm3.

## Examples

``` r
p_dalgliesh_foale_1998(soil_texture_class_usda = "S",
                       porosity = 0.1)
#> [1] 0.093
```
