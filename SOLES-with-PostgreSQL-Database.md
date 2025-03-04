# Step 1: Initial database setup

The first step is creating a database on Amazon Web Services. We have some guidance around how to do this [here](https://camaradesuk.github.io/camarades_cookbook/common-questions.html#creating-soles-databases). Please note that you can usually get a free tier database initially, but this will eventually incur costs. As a rough figure, we typically see SOLES project databases costing between £20-60 a month, depending on the size and amount of processing required. 

Once you have the database connection information, the `soles::create_tables()` function is used to create several empty tables in your database that form the basis of a soles project:

- `unique_citations`
- `retrieved_citations`
- `study_classification`
- `ml_performance`
- `full_texts`
- `pico_tag`

```
create_tables(con)
```

If you want to replace existing tables in the database with empty ones to start over (e.g. if you've worked with test data), then you can run:

```
create_tables(con, overwrite = TRUE)
```

# Step 2: Manual systematic search

## Performing manual searches

The first step toward creating a database for a SOLES project is to apply a predefined search strategy to retrieve potentially relevant citations across various literature databases. This will be a manual, time-consuming and often repetitive task - we suggest putting aside dedicated time to do this. When downloading the results of the first search, it is important to keep in mind the various export formats that are compatible with the SOLES workflow:

* PubMed: PubMed format (.txt)
* Web of Science: BibTex (.bib) or RIS (.ris) format
* Scopus: CSV (.csv) format
* Embase: RIS (.ris) or CSV (.csv) format
* PsychInfo: CSV (.csv) format
* Medline: CSV (.csv) format

## Tips and guidelines for downloading and naming files

The code that will be used to set up your SOLES project expects a main folder where all search results will be saved e.g. a folder called "manual_search". Within that, each folder should be named after the corresponding database source. For example, all of the following would be valid sub-folder names: pubmed, medline, wos, scopus, ovid, psychinfo, embase.

Literature databases have various limits for how many citations can be downloaded in one file. These could range from 1000 (Web of Science) to 10000 (PubMed), to 20000 (Scopus). This makes having a strategy for retrieving all search results very helpful, so as not to miss downloading any results. Example strategies could be downloading results per year or couple of years depending on limits, sorting A-Z and Z-A within a time range to capture all results, a combination of these, or any systematic strategy that works for you. We strongly recommend keeping notes during this process, to minimize errors. Additionally, you could try naming files consistently based on identifying information e.g. pubmed_2020.txt. If there are multiple export files from the same database and year, they could be distinguished by numbering the searches e.g. pubmed_2020_1.txt, pubmed_2020_2.txt, and so on.

# Step 3: Importing manual systematic search

Once you have performed manual searches and saved the export files, the next step is to use these results to populate the soles tables. To do this, list all the files for a given source (e.g. all Pubmed export files) and assign to an object. Then, use the `manual_upload()` function to import this into R. Refer to the documentation about this function for the full list of possible source types that can be uploaded. 

## Troubleshooting
Check that the number of records imported is as expected. If not, you may have to try a different export type or debug within the function to understand why this is happening. Please raise an issue if this happens and you are stuck. If you notice a bug, or want to add an additional source (e.g. another database) to the manual upload functionality, please do so in a new branch and create a pull request. 

Example code:
```{r}
# load soles package
library(soles)

# list search file paths
wos_files  <- list.files("wos_", full.names = T) # get all file names with pattern "wos_"
pubmed_files <- list.files("Pubmed_", full.names = T) # get all file names with pattern "Pubmed_"
embase_files r <- list.files("Embase_", full.names = T) # get all file names with pattern "Embase_"

# load in searches
wos_df    <- manual_upload(wos_files  , source = "wos")
pubmed_df <- manual_upload(pubmed_files , source = "pubmed")
embase_df <- manual_upload(embase_files , source = "embase")
```
# Step 4: Deduplicate manual search
Combine searches into one dataframe and use the `dedup_first_search()` function to remove duplicates automatically. 
Ideally, you should also review studies identified for manual deduplication but this function currently picks up too many studies to manually go through - improvements are in progress! (watch this space). Please note that this function makes use of the [ASySD R package](https://github.com/camaradesuk/ASySD).

Example code:
```{r}
combined <- rbind(wos_df_unique, pubmed_df_unqiue, embase_df_unique)
result <- dedup_first_search(combined)
unique <- result$unique
```

# Step 5: Write citation data to PostgreSQL tables

To kick start a SOLES project, we need a dataframe of all the unique citations (from result$unique above) and a dataframe of all citations retrieved in the search (combined dataframe with all the manual searches prior to deduplication). This is so we can keep track of all citations that have came into the pipeline at any point. 

During the import and deduplication process, these dataframes are largely formatted for you. 

## Unique citations table
Before we write this data to the database, make sure you have a unique citations dataframe with the following column names: 

| Column name | Description |
|------------------|------------|
| uid             | Unique identifier, typically database-accession number (e.g., wos-1221352). |
| doi             | The digital object identifier of the article. |
| author         | Author of the article. |
| year           | Year the article was published. |
| journal        | Journal where the article was published. |
| title          | Title of the article. |
| abstract       | Abstract of the article. |
| volume         | Volume of the journal where the article was published. |
| number         | Issue number of the journal where the article was published. |
| pages          | Pages of the journal where the article was published. |
| isbn           | ISBN of the article. |
| keywords       | Keywords associated with the article. |
| url            | URL to access the article. |
| date           | Date the article was published. |
| issn           | ISSN of the journal where the article was published. |
| source         | Source of the article. |
| author_country | Country of the author. |
| author_affiliation | Affiliation of the author. |
| ptype          | Publication type. |
| pmid           | PubMed ID. |
| secondarytitle | Another field for journal name/secondary title. |

If any columns are not present, create them and make them blank. 

## Combined citations table
Next, create a smaller version of the combined citations dataframe, using the columns below: 

| Column name | Description |
|--------|------------|
| uid    | Unique identifier. |
| label  | Date the article was retrieved in DDMMYY format (e.g., 120223 = 12th February 2023). |

## Writing to the database
Then, connect to the database and write these data to the tables. 

Example code: 
```{r}
unique <- unique %>%   
select(uid, doi, author, year, journal, title, abstract, volume, number, pages,
    isbn, keywords, url, date, issn, source, author_country,
    author_affiliation, ptype, pmid, secondarytitle) # select relevant cols

all_retrieved <- combined %>% 
select(uid, label) # make new smaller df with relevant cols

con <- DBI::dbConnect(RPostgres::Postgres(),
                      dbname = "postgres",
                      host = Sys.getenv("db_soles_host"),
                      port = Sys.getenv("db_soles_port"),
                      user = Sys.getenv("db_soles_user"),
                      password = Sys.getenv("db_soles_pwd")) # connect to database

DBI::dbWriteTable(con, "retrieved_citations", all_retrieved, overwrite=TRUE)  # write all retrieved studies to db
DBI::dbWriteTable(con, "unique_citations", unique , overwrite=TRUE) # write unique studies to db

```