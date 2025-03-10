# The `get_ft()` function
The `get_ft()` function is a SOLES function to retrieve full texts. It will attempt to find PDFs via four different sources.

The function has the following arguments:
- `con`: the connection info to connect to the database
- `path`: the folder to the full texts (this should be "full_texts"
- 'n': the number of records you want to retrieve full texts for. Max should be 100. Default is NULL and will retrieve max of 100
- `class_date`: the screening date, which you can filter by. Default is NULL
- `class_name`: the screening name, which you can filter by. Default is NULL
- `check_failed`: true / false. If true, will try to retrieve records which previously failed
- `email`: email address required for UnPaywall

## Unpaywall
To search UnPaywall, you must provide your email address as an argument in the function. 

## CrossRef
No additional parameters are required for the crossref search, but the [rcrossref package](https://cran.r-project.org/web/packages/rcrossref/index.html) must be installed. 

## Wiley
To search for full texts via Wiley publishers, you must obtain a text and data mining [API key from Wiley](https://onlinelibrary.wiley.com/library-info/resources/text-and-datamining). Once you have this, set it as an environment variable called WILEY_API so the function can find and use it. 

``` r
Sys.setenv(WILEY_API = "API_KEY_XXXXX") #set environment variable
```
Check that this has worked as expected
``` r
Sys.getenv("WILEY_API")
```
## Elsevier
To search for full texts via Elsevier publishers, you must obtain a full text [API key](https://dev.elsevier.com/). Once you have this, set it as an environment variable called Elsevier_API so the function can find and use it (using a similar process to above). 

# Set up tables
Create one table in your database called `full_texts` with the fields:
- `status`: character, either "found" or "failed"
- `doi`: character, the doi of your record
- `path`: character, the file path to your full texts. Files are named with DOIs with illegal characters replaced.

Do not prepopulate this table with any info unless you have already retrieved some full texts. You can create an empty dataframe using the following code:

``` r
ft <- data.frame(status = character(), doi = character(), path = character())
dbWriteTable(con, "full_texts", ft)
```

# Retrieving full texts
We recommend retrieving a maximum of 2500 full texts at a time - but you can run the code as many times as you want with sleeps in between each run (see example code below).

An example of how to run the code is:

``` r
# GitHub R packages
library(soles)

# Cran R packages
library(DBI)
library(dplyr)
library(readr)

# Set database connection
con <- dbConnect(RPostgres::Postgres(),
                 dbname = Sys.getenv("stroke_soles_dbname"),
                 host = Sys.getenv("stroke_soles_host"), 
                 port = 5432,
                 user = Sys.getenv("stroke_soles_user"),
                 password = Sys.getenv("stroke_soles_password"))

# Get ft
get_ft(con, path="full_texts") # run once or use Sys.sleep(2500) to run every ~45 mins and leave running overnight
Sys.sleep(2500)
get_ft(con, path="full_texts")
Sys.sleep(2500)
get_ft(con, path="full_texts")
Sys.sleep(2500)
get_ft(con, path="full_texts")
Sys.sleep(2500)
get_ft(con, path="full_texts")
Sys.sleep(2500)
get_ft(con, path="full_texts")
Sys.sleep(2500)
get_ft(con, path="full_texts")
Sys.sleep(2500)
get_ft(con, path="full_texts")
Sys.sleep(2500)
get_ft(con, path="full_texts")
Sys.sleep(2500)
get_ft(con, path="full_texts")
```

Or use a for loop to run the code continuously: 

``` r
for (i in 1:100) {
  get_ft(con, path="full_texts")
  Sys.sleep(20)
}
```