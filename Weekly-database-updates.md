# The search functions
**Note: the SCOPUS API does not accept index terms, so do not include these in your search strategy**
Use `scopus_search()`,  `wos_search()`, and `pubmed_search()` to retrieve recent citations from different databases. The key arguments are shown below:
- `query`: Query to search for.
- `api_key`: api key [relevant to `scopus_search` only]
- `retMax`: Maximum number of citations to retrieve. Defaults to 2000. [relevant to `scopus_search` only]
- `timespan`: time frame for search, options are: 1week, 2week, 1month 

## `combine_searches()`
Combines search dataframes into one with a consistent format for other soles functions.
- `...`: dataframes with search results to combine into one

# The `check_if_retrieved()` function
- `con`: database connection
- `citations`: a dataframe of combined search results

# Get additional metadata
Some citations will be missing DOIs. Use the `get_missing_dois()` function to pull in missing DOIs and the `get_missing_abstracts()` function to pull in missing abstract data.

- `con`: SQL database connection
- `citations`: a dataframe of combined search results

```r
new_citations <- check_if_retrieved(con, combined_result)
```

# Remove duplicate citations
You should now find and remove duplicate citations across databases e.g. the same citation in pubmed and web of science. You will also need to identify duplicate citations (same bibliographic record) which exist in your soles database already and ensure we aren't adding new citations which are already there.

Identify new unique studies which aren't present in the database already using the `get_new_unique()` function. For more detail on how this function works, look into the code and refer to the ASySD R package. 

```r
# get new studies
new_citations_unique <- get_new_unique(con, new_citations)
```
# Append new citations to database
Finally, add the dataframe of new unique citations to your `unique_citations` table. 


# Example workflow
``` r
wos_query <- "TS=alzheimer"
scopus_query <- "Alzheimer*"
pubmed_query <- "\"Alzheimer Disease\" [All Fields] OR \"alzheimers disease\"[All Fields] OR alzheimer*[All Fields]"

pubmed  <- pubmed_search(pubmed_query, timespan = "1week")
wos <- wos_search(wos_query, timespan = "1week")
scopus <- scopus_search(scopus_query, api_key= Sys.getenv("SCOPUS_API_TOKEN"), retMax = 2000)

# combine search results into one dataframe
combined_result <- combine_searches(pubmed, wos, scopus)

# update retrieved citations table
new_citations <- check_if_retrieved(con, combined_result)

# find additional DOIs
new_citations <- get_missing_dois(new_citations)

# find additional abstracts
new_citations <- get_missing_abstracts(new_citations)

# get new studies
new_citations_unique  <- get_new_unique(con, new_citations, prev_months = 3)

# add new studies to unique_citations table
dbWriteTable(con, "unique_citations", new_citations_unique, append=TRUE)
```

