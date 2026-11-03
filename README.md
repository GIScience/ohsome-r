
<!-- README.md is generated from README.Rmd. Please edit that file -->

# ohsome R package (retired)

<!-- badges: start -->

[![LICENSE](https://img.shields.io/github/license/GIScience/ohsome-r)](https://github.com/GIScience/ohsome-r/blob/main/LICENSE.md)
[![status:
archive](https://github.com/GIScience/badges/raw/master/status/archive.svg)](https://github.com/GIScience/badges#archive)
<!-- badges: end -->

## Status

**The ohsome R package is retired and no longer maintained.** It has
been archived on <a href="https://CRAN.R-project.org/package=ohsome"
target="blank">CRAN</a>.

The last release of the package, ohsome 0.2.2, was a client for version
1 of the
<a href="https://docs.ohsome.org/ohsome-api/v2/" target="blank">ohsome
API</a>. Version 1 of the ohsome API is shut down on November 30, 2026,
so installing ohsome 0.2.2 from the CRAN archive or from this repository
will not give you a working client.

The ohsome API itself remains available in version 2. It is easy to use
directly from R with
<a href="https://httr2.r-lib.org" target="blank">httr2</a>,
<a href="https://r-spatial.github.io/sf/" target="blank">sf</a> and
<a href="https://arrow.apache.org/docs/r/" target="blank">arrow</a>.
This README shows how to do so: it translates the examples of the ohsome
package into plain R code. For details on the API, see the
<a href="https://docs.ohsome.org/ohsome-api/v2/" target="blank">ohsome
API documentation</a> and its
<a href="https://docs.ohsome.org/ohsome-api/v2/migration_guide.html"
target="blank">migration guide</a> from version 1.

## Setup

The examples use the following packages:

``` r
install.packages(c(
    "httr2", "sf", "arrow", "dplyr", "tidyr", "ggplot2",
    "mapview", "nominatimlite"
))
```

Requests to the statistics and extraction endpoints of the ohsome API
require an API key. You can get an API key for free by
<a href="https://account.heigit.org/signup" target="blank">signing
up</a>. To keep the key out of your scripts, add it to your `.Renviron`
file (e.g. open it with `usethis::edit_r_environ()`) and restart R:

    OHSOME_API_KEY=<your-api-key>

## Helper functions

The following functions are all you need to send requests to the ohsome
API and to read their responses. Copy them into your own scripts.

`ohsome_request()` sends a request to an endpoint of the ohsome API with
the API key and the query parameters as a JSON body. The ohsome API
limits the number of requests per minute, so the request is retried
after a minute if the limit is exceeded (HTTP 429):

``` r
library(httr2)
library(dplyr)
library(ggplot2)
library(mapview)

# the default CartoDB basemaps require an API key
mapviewOptions(basemaps = "OpenStreetMap")

ohsome_request <- function(endpoint, body, path = NULL) {
    request("https://api.heigit.org/ohsome-api/v2") |>
        req_url_path_append(endpoint) |>
        req_headers(
            Authorization = Sys.getenv("OHSOME_API_KEY"),
            .redact = "Authorization"
        ) |>
        req_body_json(body, auto_unbox = TRUE) |>
        req_retry(
            max_tries = 3,
            is_transient = \(resp) resp_status(resp) %in% c(429, 503),
            after = \(resp) if (resp_status(resp) == 429) 60 else NA
        ) |>
        req_error(body = \(resp) resp_body_string(resp)) |>
        req_perform(path = path)
}

# The ohsome API returns timestamps as ISO 8601 strings in UTC
parse_time <- function(x) {
    as.POSIXct(x, format = "%Y-%m-%dT%H:%M:%OSZ", tz = "UTC")
}
```

The extraction endpoints return
<a href="https://geoparquet.org/" target="blank">GeoParquet</a> files.
`ohsome_extract()` downloads such a file and converts it into an `sf`
object, with the OSM tags as named character vectors in a list column:

``` r
ohsome_extract <- function(endpoint, body) {
    path <- tempfile(fileext = ".parquet")
    ohsome_request(endpoint, body, path = path)

    tbl <- arrow::read_parquet(path, as_data_frame = FALSE)

    # convert 64-bit integers such as OSM IDs to double instead of integer64
    for (name in names(tbl)) {
        if (tbl$schema[[name]]$type$ToString() == "int64") {
            tbl[[name]] <- tbl[[name]]$cast(arrow::float64())
        }
    }

    df <- as.data.frame(tbl)

    # tags are stored as lists of key-value pairs
    for (name in intersect(c("tags", "tags_before", "changeset_tags"), names(df))) {
        df[[name]] <- lapply(df[[name]], \(t) setNames(as.character(t$value), t$key))
    }

    # drop nested bbox column, which is redundant with sf::st_bbox()
    df$bbox <- NULL

    geometry <- sf::st_as_sfc(
        structure(lapply(df$geom, as.raw), class = "WKB"),
        crs = 4326
    )
    df$geom <- NULL

    sf::st_sf(df, geometry = geometry)
}
```

## Metadata

The metadata endpoint does not require an API key. It provides the
attribution and the temporal extent of the available OSM data:

``` r
metadata <- request("https://api.heigit.org/ohsome-api/v2/metadata") |>
    req_perform() |>
    resp_body_json()

metadata$attribution$text
#> [1] "© OpenStreetMap contributors"
metadata$temporalExtent
#> $start
#> [1] "2007-10-08T00:00:00Z"
#> 
#> $end
#> [1] "2026-12-02T17:11:09Z"
```

## Statistics on OSM features

The `stats/features/count`, `stats/features/length` and
`stats/features/area` endpoints return the count, length or area of
OpenStreetMap features with given properties, within a given area of
interest and at given points in time.

Let us request the number of breweries on OSM in the region of Franconia
at the first of each month between 2010 and 2025. The area of interest
has to be a single bounding box or a single (MULTI)POLYGON in Well-Known
Text. Here, we use the `sf` object `franconia` that is included in the
<a href="https://r-spatial.github.io/mapview/"
target="blank">mapview</a> package. It contains the polygons of the 37
districts of the region, which we combine into a single polygon:

``` r
breweries <- ohsome_request("stats/features/count.json", list(
    aoi = sf::st_as_text(sf::st_union(franconia)),
    filter = "craft=brewery",
    time = list(start = "2010-01-01", end = "2025-01-01", interval = "P1M")
)) |>
    resp_body_json(simplifyVector = TRUE)

as_tibble(breweries$result) |>
    mutate(timestamp = parse_time(timestamp)) |>
    ggplot(aes(x = timestamp, y = value)) +
    geom_line()
```

<img src="figures/README-pipe-1.svg" alt="" width="900" />

The ohsome API accepts a single area of interest per request. To get the
number of breweries per district, send one request per district.
Densities are calculated from the counts and the areas of the districts:

``` r
mittelfranken <- filter(franconia, district == "Mittelfranken")

mittelfranken$breweries <- sapply(sf::st_geometry(mittelfranken), function(aoi) {
    response <- ohsome_request("stats/features/count.json", list(
        aoi = sf::st_as_text(aoi),
        filter = "craft=brewery",
        time = "2025-01-01"
    ))
    resp_body_json(response, simplifyVector = TRUE)$result$value
})

mittelfranken |>
    mutate(density = breweries / as.numeric(sf::st_area(geometry)) * 1e6) |>
    mapview(zcol = "density", layer.name = "Breweries per sqkm")
```

<img src="figures/README-density-1.png" alt="" width="900" />

Statistics on features can be grouped by the values of an OSM tag key.
The response contains the totals of all features matching the filter as
well as one series of values per group. A bounding box can be given as a
numeric vector (`xmin`, `ymin`, `xmax`, `ymax`):

``` r
trees <- ohsome_request("stats/features/count.json", list(
    aoi = c(8.625, 49.3711, 8.7334, 49.4397),
    filter = "natural=tree and geometry:point",
    time = list(start = "2016-01-01", end = "2024-01-01", interval = "P4Y"),
    groupBy = list(type = "byTag", key = "leaf_type")
)) |>
    resp_body_json(simplifyVector = TRUE)

tibble(
    timestamp = parse_time(trees$result$timestamp),
    total = trees$result$value,
    as_tibble(trees$result$group)
) |>
    tidyr::pivot_longer(-timestamp, names_to = "group")
#> # A tibble: 12 × 3
#>    timestamp           group        value
#>    <dttm>              <chr>        <int>
#>  1 2016-01-01 00:00:00 total         1982
#>  2 2016-01-01 00:00:00 broadleaved   1122
#>  3 2016-01-01 00:00:00 leafless         0
#>  4 2016-01-01 00:00:00 needleleaved    33
#>  5 2020-01-01 00:00:00 total         3133
#>  6 2020-01-01 00:00:00 broadleaved   2106
#>  7 2020-01-01 00:00:00 leafless         1
#>  8 2020-01-01 00:00:00 needleleaved    36
#>  9 2024-01-01 00:00:00 total         4884
#> 10 2024-01-01 00:00:00 broadleaved   3269
#> 11 2024-01-01 00:00:00 leafless         1
#> 12 2024-01-01 00:00:00 needleleaved    61
```

## Statistics on OSM contributions and contributors

The `stats/contributions/count` endpoint counts contributions (edits) to
OSM features and the `stats/contributors/count` endpoint counts distinct
contributors within time bins. Here, we show the number of users editing
buildings in Nepal before, during and after the earthquake 2015:

``` r
nepal <- ohsome_request("stats/contributors/count.json", list(
    aoi = c(80.0586, 26.3477, 88.2015, 30.4469),
    filter = "building=* and geometry:polygon",
    time = list(start = "2015-03-01", end = "2015-08-01", binSize = "P1M")
)) |>
    resp_body_json(simplifyVector = TRUE)

as_tibble(nepal$result) |>
    mutate(across(c(start, end), parse_time))
#> # A tibble: 5 × 3
#>   start               end                 value
#>   <dttm>              <dttm>              <int>
#> 1 2015-03-01 00:00:00 2015-04-01 00:00:00    84
#> 2 2015-04-01 00:00:00 2015-05-01 00:00:00  3482
#> 3 2015-05-01 00:00:00 2015-06-01 00:00:00  3100
#> 4 2015-06-01 00:00:00 2015-07-01 00:00:00   461
#> 5 2015-07-01 00:00:00 2015-08-01 00:00:00   186
```

## Extracting OSM features

The `extraction/features` endpoint extracts OSM features with their
geometries, tags and metadata.

The following request extracts the buildings within 500 m of Heidelberg
main station and visualizes the values of their `building:levels` tag
(if available):

``` r
hd_station_500m <- sf::st_point(c(8.67542, 49.40347)) |>
    sf::st_sfc(crs = 4326) |>
    sf::st_buffer(500)

ohsome_extract("extraction/features.parquet", list(
    aoi = sf::st_as_text(hd_station_500m),
    filter = "building=* and type:way",
    time = "2025-01-01"
)) |>
    # buildings clipped at the area of interest can be geometry collections
    sf::st_collection_extract("POLYGON") |>
    mutate(level = as.numeric(sapply(tags, `[`, "building:levels"))) |>
    mapview(zcol = "level", lwd = 0, alpha.regions = 1, layer.name = "Building level")
```

<img src="figures/README-building_levels-1.png" alt="" width="900" />

With a time range instead of a single timestamp, the endpoint returns
all versions of the features that were valid within the time range (full
history). Here, we visualize the year in which the current version of
each building was created:

``` r
ohsome_extract("extraction/features.parquet", list(
    aoi = sf::st_as_text(hd_station_500m),
    filter = "building=* and type:way",
    time = list(start = "2015-01-01", end = "latest")
)) |>
    sf::st_collection_extract("POLYGON") |>
    filter(valid_to_timestamp > Sys.time()) |>
    mutate(year = as.numeric(format(edit_timestamp, "%Y"))) |>
    mapview(zcol = "year", lwd = 0, alpha.regions = 1, layer.name = "Year of last edit")
```

<img src="figures/README-buildings-1.png" alt="" width="900" />

## Extracting OSM collections and contributions

The `extraction/collections` and `extraction/collections_members`
endpoints extract OSM relations that do not represent polygons, such as
bus routes, either as a whole or as their individual members. The
`extraction/contributions` endpoint extracts all contributions within a
time range, including the type of contribution and the tags before the
edit.

In the following example, we extract all contributions to amenities in
the Berlin city district of Neukölln in March 2024 and visualize the
ones that changed tags:

``` r
neukoelln <- nominatimlite::geo_lite_sf("Berlin Neukoelln", points_only = FALSE)

ohsome_extract("extraction/contributions.parquet", list(
    aoi = sf::st_as_text(sf::st_union(neukoelln)),
    filter = "amenity=*",
    time = list(start = "2024-03-01", end = "2024-04-01")
)) |>
    filter(contribution_type %in% c("TAG", "TAG_GEOMETRY")) |>
    mapview(layer.name = "Amenities with tag changes")
```

<img src="figures/README-contribution_extraction-1.png" alt="" width="900" />

## Areas of interest

The ohsome API accepts a single area of interest per request: either a
bounding box as a numeric vector (`xmin`, `ymin`, `xmax`, `ymax`) or a
single (MULTI)POLYGON in Well-Known Text, in WGS 84 coordinates. The sf
package converts most spatial data into these formats:

- `sf::st_as_text()` converts `sf`/`sfc` geometries into Well-Known
  Text. Combine multiple geometries with `sf::st_union()` first, or send
  one request per geometry.
- `as.numeric(sf::st_bbox(x))` returns the bounding box of any `sf`
  object.
- `sf::st_buffer()` turns points into circles, which replace the
  bounding circles of ohsome API version 1.
- `sf::st_transform(x, 4326)` converts geometries into WGS 84.

## From ohsome functions to ohsome API requests

The following table shows which requests to version 2 of the ohsome API
replace the functions of ohsome 0.2.2. All requests are `POST` requests
with a JSON body, except for the metadata request. The statistics
endpoints return JSON (`.json`) or CSV (`.csv`), the extraction
endpoints return GeoParquet (`.parquet`).

| ohsome 0.2.2 | ohsome API v2 |
|----|----|
| `ohsome_get_metadata()` | `GET metadata` |
| `ohsome_elements_count()`, `_length()`, `_area()` | `stats/features/count`, `/length`, `/area` |
| `ohsome_elements_perimeter()` | not available |
| `ohsome_contributions_count()` | `stats/contributions/count` |
| `ohsome_contributions_count(latest = TRUE)` | `stats/currentness/count`, `/length`, `/area` |
| `ohsome_users_count()` | `stats/contributors/count` |
| `ohsome_elements_geometry()`, `_bbox()`, `_centroid()` | `extraction/features` with a single timestamp; bounding boxes are included, use `sf::st_centroid()` for centroids |
| `ohsome_elementsFullHistory_*()` | `extraction/features` with a time range |
| `ohsome_contributions_geometry()`, `_bbox()`, `_centroid()` | `extraction/contributions` |
| (relations such as routes as geometry collections) | `extraction/collections`, `extraction/collections_members` |
| `return_value = "density"` | divide by `sf::st_area()` of the area of interest |
| `return_value = "ratio"` | send two requests and divide the results |
| `grouping = "boundary"` | one request per area of interest |
| `grouping = "key"` or `"type"` | one request per key or type |
| `grouping = "tag"`, `set_groupByKey()` | `groupBy = list(type = "byTag", key = ...)` |
| `bpolys`, `bboxes`, `bcircles`, `set_boundary()` | `aoi` (see [Areas of interest](#areas-of-interest)) |
| `clipGeometry` | `clip` |
| `properties`, `set_properties()` | not needed; all properties are always returned |
| `filter2` | not available |
| `time = "2010/2020/P1Y"` | `time = list(start = "2010-01-01", end = "2020-01-01", interval = "P1Y")` (`binSize` for contributions and contributors) |
| lists of timestamps (`"2020-01-01,2021-03-01"`) | one request per timestamp |

Filters can be checked with the `filter/validation` endpoint. For all
endpoints and their parameters, see the
<a href="https://docs.ohsome.org/ohsome-api/v2/reference/api.html"
target="blank">API reference</a>.

## How to cite

When using OpenStreetMap history data from the ohsome API in a
publication, please cite the OSHDB:

> Raifer, M., Troilo, R., Mocnik, F.-B., & Schott, M. (2021). OSHDB -
> OpenStreetMap History Data Analysis (0.7.2). Zenodo.
> <https://doi.org/10.5281/zenodo.5512545>

For scientific papers on the analysis of OSM history data, please
consider to additionally cite the technical paper describing the OSHDB:

> Raifer, M., Troilo, R., Kowatsch, F., Auer, M., Loos, L., Marx, S.,
> Przybill, K., Fendrich, S., Mocnik, F.-B., & Zipf, A. (2019). OSHDB: a
> framework for spatio-temporal analysis of OpenStreetMap history data.
> *Open Geospatial Data, Software and Standards*, 4(1), 3.
> <https://doi.org/10.1186/s40965-019-0061-3>

------------------------------------------------------------------------
