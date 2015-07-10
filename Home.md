# ElyonCrawler documentation #

## Introduction ##

ElyonCrawler is a Python-based web crawler aimed at retrieving verdicts and technical documents from the websites of the Israeli Supreme Court. It is written in Python3 and utilizes the *BeautifulSoup* library for DOM manipulation, and the *sqlite* library for database creation.

## Credits ##

This code was written by Daniel Mittelman as a project submission to Prof. Yossi Gil. This code may be used and modified without limitations for academic purposes **only**. Any other use of this code, including commercial use, is unauthorized unless approved in writing by the creator.

## Installation ##

Installing the crawler on a machine is pretty easy. Since the crawler is a Python script, all that it takes is to download the script files and to place them on the machine the crawler will be running on.

Prerequisites:

* Python >= 3.4.0

* BeautifulSoup 4 (can be obtained using Python's *pip* module)

* At least 512MB of RAM

## Usage ##

While ElyonCrawler is designed to perform a very specific task, it offers a certain level of configurability.
To display the full list of available configuration flags, run:

```
#!bash
elyon --help
```

The main ones are:

* **-b, -e**: Run the crawler in a specific period of time, starting at the date provided via the -b flag and ending at the date provided via the -e flag. To run the crawler on the publications made on the first week of July 2010, run:

```
#!bash

elyon -b 01/07/2010 -e 07/07/2010
```

* **-c**: Change the number of concurrent crawl threads (the number of HTTP requests that can be sent in parallel to the server). Numeric value between 1-10. Default is 5.

* **-T**: Include technical documents (This increases the number of retrieved documents by a factor of 10). Default is false.

* **-F**: Download and store the full document text (This increases the output size by a factor of 30-50!). Default is false.


Note: If the output file specified already exists, and is well formatted, the crawler will append the results to the existing database and log file. This allows for the crawling process to be executed intermittently, or for results to be incrementally collected over a period of time. This allows, for example, to run the crawler once to collect all the available verdicts, and then to run it on a daily basis to keep the local database fresh.

## Timings ##

Executing the crawler over a period of one week, including technical documents, takes on average 3-6 minutes.

Executing the crawler over the entire verdict database, including technical documents, can take up to 60 hours, and largely depends on the remote servers' load and local CPU and memory available for the script to run, especially when using a high number of threads.

## Failures and retries ##

The script is designed to handle unforeseen failures of the local machine and the remote servers, like loss of Internet connection, timeouts in requests, malformed input and remote server crashes (running the crawler with its maximum thread count may result in crashes, so using the default thread count is recommended). 

The crawler keeps track of failures (either single verdicts, whole pages or entire intervals) by storing them in a list and serializing the list to file when the script exits (either by user request or a critical exception). After the crawler has finished running, you can rerun it again to retry failures only by using the **-r** flag. For example, if the crawler was executed and a failure file called elyon_1605150917.fails was created, you can retry the failed verdicts by running:

```
#!bash
elyon -r elyon_1605150917.fails
```

## Crawler netiquette ##

Web crawlers are usually committed to a certain level of etiquette so they don't cause remote server DoS or upset their owners. Even though the remote servers are government servers, stored within the gov.il project ("Mimshal Zamin"), the software running on those servers is antiquated and tends to crash upon the slightest sign of problem. Hence the crawler is committed to a certain level of netiquette:

* All HTTP requests are signed with a unique user agent - "Mozilla/5.0 ElyonCrawler v1.0"

* Although the thread count and timeout variables are configurable, it is recommended to use the default settings to prevent crashing the remote servers (which has happened a few times during testing). Raising the crawler's rate may be done for short periods of work (up to 30 minutes of crawling time), but is not recommended for prolonged periods.


## Output database schema ##

The output database has up to 4 tables created according to the following schema:


* **verdicts** - The main table, containing the verdict metadata. Fields:
    * **row_id** - Unique foreign key
    * **date** - The verdict's publication date
    * **case_id** - The case ID (e.g. 1234/15)
    * **court** - The court's function
    * **subject** - The case's title (A vs. B)
    * **status** - The case's status (open/closed/confidential)
    * **is_unanimous** - 1 if the resolution was rendered by a single judge or by several judges unanimously, 0 if the decision was rendered on a majority basis. -1 means that the crawler could not determine the value.
    * **court_fees_mandated** - 1 if a decision was made that one of sides pays the court fees, 0 otherwise (or -1 if the value could not be determined)
    * **is_technical** - "1" if the document is technical, "0" otherwise.
    * **verdict_type** - The type of document/verdict published.
    * **verdict_url** - The direct URL of the document


* **verdict_judges** - A list of judges present at cases. Fields:
    * **row_id** - The verdict's row_id
    * **judge_name** - The name of the judge present


* **verdict_parties** - A list of parties involved with the cases. Fields:
    * **row_id** - The verdict's row_id
    * **side** - The side of the party (requesting / responding)
    * **side_name** - The full name of the party
    * **legal_representation** - If available, the name of the person representing the party at the trial

* **verdict_fulltext** - Optional table, created only when using the **-F** flag. Contains the full text of the document.