Brickman data
================

What we call the “Brickman” data, is a suite of outputs of model runs
using the
[BNAM](https://publications.gc.ca/site/eng/9.863983/publication.html).
Runs were made for “PRESENT” (1982–2013), 2055 and 2075. For the latter
two parameters were set to account for two scenarios:
[RCP4.5](https://en.wikipedia.org/wiki/Representative_Concentration_Pathway#RCP_4.5)
(intermediate case) and
[RCP8.5](https://en.wikipedia.org/wiki/Representative_Concentration_Pathway#RCP_8.5)
(business as usual case). For all years and scenarios both annual mean
and monthly mean projections were produced.

We have developed a small database of of these scenarios and years, and
we provide tools to allow you so easily read these into data objects
that you can manipulate.

First we can read in a small table (aka database) that provides
information about the files we have provided.

``` r
DB = brickman_database() |>
  print()
```

    ## # A tibble: 82 × 4
    ##    scenario year    interval var  
    ##    <chr>    <chr>   <chr>    <chr>
    ##  1 PRESENT  PRESENT ann      MLD  
    ##  2 PRESENT  PRESENT ann      Sbtm 
    ##  3 PRESENT  PRESENT ann      SSS  
    ##  4 PRESENT  PRESENT ann      SST  
    ##  5 PRESENT  PRESENT ann      Tbtm 
    ##  6 PRESENT  PRESENT ann      U    
    ##  7 PRESENT  PRESENT ann      V    
    ##  8 PRESENT  PRESENT ann      Xbtm 
    ##  9 PRESENT  PRESENT mon      MLD  
    ## 10 PRESENT  PRESENT mon      Sbtm 
    ## # ℹ 72 more rows

Your might be wondering “what are these variables?” Some details can be
found by calling `brickman_variables()`,

``` r
brickman_variables("all")
```

    ## # A tibble: 18 × 5
    ##    name  group  longname    description               units    
    ##    <chr> <chr>  <chr>       <chr>                     <chr>    
    ##  1 depth static Bathy_depth bathymetric depth         "m"      
    ##  2 mask  static land_mask   land mask                 ""       
    ##  3 SST   ann    SST_ann     annual SST                "C"      
    ##  4 SST   mon    SST         monthly SST               "C"      
    ##  5 MLD   ann    MLD_ann     annual mixed layer depth  "m"      
    ##  6 MLD   mon    MLD         monthly mixed layer depth "m"      
    ##  7 SSS   ann    SSS_ann     annual SSS                "psu"    
    ##  8 SSS   mon    SSS         monthly SSS               "psu"    
    ##  9 Tbtm  ann    Tbtm_ann    annual Tbtm               "C"      
    ## 10 Tbtm  mon    Tbtm        monthly Tbtm              "C"      
    ## 11 Sbtm  ann    Sbtm_ann    annual Sbtm               "psu"    
    ## 12 Sbtm  mon    Sbtm        monthly Sbtm              "psu"    
    ## 13 Xbtm  ann    Xbtm_ann    annual Xbtm               "unknown"
    ## 14 Xbtm  mon    Xbtm        monthly Xbtm              "unknown"
    ## 15 U     ann    U_ann       annual U                  "m/s"    
    ## 16 U     mon    U           monthly U                 "m/s"    
    ## 17 V     ann    V_ann       annual V                  "m/s"    
    ## 18 V     mon    V           monthly V                 "m/s"
