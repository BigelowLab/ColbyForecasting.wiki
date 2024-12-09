Coastlines
================

We’ll use coastline data from the [Natural
Earth](https://www.naturalearthdata.com/) to represent the coastline of
the northwest Atlantic (mid-Atlantic states to southern maritime
provinces).

# Citation

The data are in the [public
domain](https://en.wikipedia.org/wiki/Public_domain) which means they
are free to downlaod and use. It also means the citation (or
attribution) is voluntary. The authors of Natural Earth have suggestions
about [how to cite the
data](https://www.naturalearthdata.com/about/terms-of-use/).

# Loading data into R

Here we show how to very simple load the data at three different
resolutions (coarse, medium and detail). We have used the (rnaturalearth
R package)\[<https://github.com/ropensci/rnaturalearth>\] in conjunction
with the [sf R package](https://r-spatial.github.io/sf/) to crop and
simplify data for this project.

``` r
coarse = read_coastline("coarse")
medium = read_coastline("medium")
detail = read_coastline("detail")

plot(coarse, col = "gray", lwd = 7, axes = TRUE, reset = FALSE)
plot(medium, col = "orange", lwd = 4, add = TRUE)
plot(detail, col = "purple", lwd = 1, add = TRUE)
```

![](Coastlines_files/figure-gfm/unnamed-chunk-1-1.png)<!-- -->

You can see that the coarse is very much cartoon-ish, but medium and
detail are pretty close. Because medium and detail are so close, we set
the default to **medium**, but you can chose which makes sense for you.
