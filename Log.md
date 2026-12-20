# Working log

This is a log of all steps taken in the development of this project.

(Formatting note: for writing this log, I changed from .txt to .md and learned the basics of formatting by asking AI; both so I can visually follow my process better, and also for practice for the notebook deliverable)


## 01/12/2026

# Data Collection

## Step A: Table of Companies

This is a log of all that was done to obtain the data.

To request data from Wikidata, AI was used to write the queries, as this was beyond the scope of our classes.




### A-01: How many companies have a logo?
```
# AI WRITTEN CODE:
# How many companies (any kind of business) have a logo?
SELECT (COUNT(DISTINCT ?company) AS ?companiesWithLogo) WHERE {
  ?company wdt:P31/wdt:P279* wd:Q4830453;
           wdt:P154 ?logo.
}
```

**Response**: 60938

This is more than the "thousands" of logos James told me to acquire in his email; so it is a good sized data set.
For the full analysis I still need more information rather than just the logos, so I'll trim down the data set by only using logos of companies that have the extra information I'll need (Country + Industry)

### A-02: How many companies have a logo, a country and an industry?
```
# AI WRITTEN CODE:
# Companies with a logo AND a country AND an industry
SELECT (COUNT(DISTINCT ?company) AS ?n) WHERE {
  ?company wdt:P31/wdt:P279* wd:Q4830453;
           wdt:P154 ?logo;
           wdt:P17 ?country;
           wdt:P452 ?industry.
}
```
**Response**: "Upstream request timeout"

I have no idea what went wrong. Asking AI, apparently, in Line 3, (wdt:P31/wdt:P279* wd:Q4830453), the "*" tells Wikidata to climb the whole family tree of business types for every candidate: a bakery is a kind of shop, which is a kind of retailer, which is a kind of business. Doing that for 60,000 companies, didn't fit in 60 seconds.
Fixing that:

### A-02_2
```
# AI WRITTEN CODE:
# Logo + country + industry (industry used as the company filter)
SELECT (COUNT(DISTINCT ?company) AS ?n) WHERE {
  ?company wdt:P452 ?industry;
           wdt:P154 ?logo;
           wdt:P17 ?country.
}
```
**Response**: 30811

30k logos and companies is more than enough. I'll move on with this group. If dealing with 30k images becomes too much, I'll find a way to shrink the data set w/o losing quality.
To work with the information, I'll download the images + text for a table (names, countries, industry, file name); 
To test if the table works:

### A-03: Full dataset sample
```
# AI WRITTEN CODE:
# SAMPLE (20 rows) of the full table, to see its shape before the big pull
SELECT ?company ?companyLabel ?logo ?rank ?logoStart ?countryLabel ?industryLabel ?founded WHERE {
  ?company wdt:P452 ?industry;
           wdt:P17 ?country;
           p:P154 ?logoStatement.
  ?logoStatement ps:P154 ?logo;
                 wikibase:rank ?rank.
  FILTER(?rank != wikibase:DeprecatedRank)          # skip logos marked as outdated
  FILTER NOT EXISTS { ?logoStatement pq:P582 ?end } # skip logos with an end date
  OPTIONAL { ?logoStatement pq:P580 ?logoStart. }   # when the logo was adopted, if known
  OPTIONAL { ?company wdt:P571 ?founded. }          # founding date, if known
  SERVICE wikibase:label { bd:serviceParam wikibase:language "en". }
}
LIMIT 20
```
**Response**: upstream request timeout

I don't really understand what is going on here... Asked Claude to see what went wrong, because if it goes over the 60s limit with 20 rows, there's absolutely no way the site will handle 30k requests.
Apparently, "LIMIT 20" on the end doesn't limit the work being done to 20 rows; it still requests all the work, but only SHOWS 20 rows. 
So far, I was using Wikidata Query Service for this. Claude suggested changing to QLever as it is more robust and can handle this type of work better.

Trying on QLever:

### A-03_2
```
# AI WRITTEN CODE:
PREFIX wd: <http://www.wikidata.org/entity/>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX p: <http://www.wikidata.org/prop/>
PREFIX ps: <http://www.wikidata.org/prop/statement/>
PREFIX pq: <http://www.wikidata.org/prop/qualifier/>
PREFIX wikibase: <http://wikiba.se/ontology#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?company ?companyLabel ?logo ?rank ?logoStart ?countryLabel ?industryLabel ?founded WHERE {
  ?company wdt:P452 ?industry ;
           wdt:P17 ?country ;
           p:P154 ?logoStatement .
  ?logoStatement ps:P154 ?logo ;
                 wikibase:rank ?rank .
  FILTER(?rank != wikibase:DeprecatedRank)
  MINUS { ?logoStatement pq:P582 ?end }
  OPTIONAL { ?logoStatement pq:P580 ?logoStart }
  OPTIONAL { ?company wdt:P571 ?founded }
  OPTIONAL { ?company rdfs:label ?companyLabel . FILTER(LANG(?companyLabel) = "en") }
  OPTIONAL { ?country rdfs:label ?countryLabel . FILTER(LANG(?countryLabel) = "en") }
  OPTIONAL { ?industry rdfs:label ?industryLabel . FILTER(LANG(?industryLabel) = "en") }
}
LIMIT 20
```

It worked; but out of 20 results, 18 have the same logo. Don't know why exactly, but will not fix it with AI, as this is what I'd consider "cleaning up the dataset", one of the things we're doing for the assignment.
Some of the results have Countries of origin that no longer exist (e.g. German Reich or East Germany); this is something I'll need to clean up later as well.

The company that repeated 18 times is called "Julius Pintsch AG"; googling it, I found it no longer exists. My query needs to be only for companies that exist, otherwise my usable data would shrink immensely after excluding every company that has existed at any point in history and then stopped existing. I need to at least guarantee a data set that will be usable and current for my exploration and questions.
Apparently, if they don't currently exist, they get a "dissolved" tag in wikidata.
Accounting only for companies that exist:

### A-03_3
```
# AI WRITTEN CODE:
PREFIX wd: <http://www.wikidata.org/entity/>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX p: <http://www.wikidata.org/prop/>
PREFIX ps: <http://www.wikidata.org/prop/statement/>
PREFIX pq: <http://www.wikidata.org/prop/qualifier/>
PREFIX wikibase: <http://wikiba.se/ontology#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?company ?companyLabel ?logo ?rank ?logoStart ?countryLabel ?industryLabel ?founded WHERE {
  ?company wdt:P452 ?industry ;
           wdt:P17 ?country ;
           p:P154 ?logoStatement .
  ?logoStatement ps:P154 ?logo ;
                 wikibase:rank ?rank .
  FILTER(?rank != wikibase:DeprecatedRank)
  MINUS { ?logoStatement pq:P582 ?end }
  MINUS { ?company wdt:P576 ?dissolved }
  OPTIONAL { ?logoStatement pq:P580 ?logoStart }
  OPTIONAL { ?company wdt:P571 ?founded }
  OPTIONAL { ?company rdfs:label ?companyLabel . FILTER(LANG(?companyLabel) = "en") }
  OPTIONAL { ?country rdfs:label ?countryLabel . FILTER(LANG(?countryLabel) = "en") }
  OPTIONAL { ?industry rdfs:label ?industryLabel . FILTER(LANG(?industryLabel) = "en") }
}
LIMIT 20
```

This removed "Julius Pintsch AG", and all results seem to exist when googled.
Result 6 came out without a company name or an industry; will have to clean this up later as well (not doing it with AI); going to its wikidata page manually, I can find the name to be "Seine-et-Marne Attractivité", but the whole point is that we don't want to do things manually, so I'll figure out how to clean it up later.
If we're removing companies that don't exist anymore, I need to check how much the amount of logos drops from 30k; to check:

### A-04: How many companies have a logo (on wikidata) and still exist?
```
# AI WRITTEN CODE:
PREFIX wd: <http://www.wikidata.org/entity/>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX p: <http://www.wikidata.org/prop/>
PREFIX ps: <http://www.wikidata.org/prop/statement/>
PREFIX pq: <http://www.wikidata.org/prop/qualifier/>
PREFIX wikibase: <http://wikiba.se/ontology#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT (COUNT(DISTINCT ?company) AS ?n) WHERE {
  ?company wdt:P452 ?industry ;
           wdt:P17 ?country ;
           wdt:P154 ?logo .
  MINUS { ?company wdt:P576 ?dissolved }
}
```
**Response**: 27,495

a ~10% reduction is less than what I was expecting. I'll move on for now but keep an eye out for anything that might be polluting my dataset
Now to get the whole list:

### A-05: Getting the full dataset table
```
# AI WRITTEN CODE:
PREFIX wd: <http://www.wikidata.org/entity/>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX p: <http://www.wikidata.org/prop/>
PREFIX ps: <http://www.wikidata.org/prop/statement/>
PREFIX pq: <http://www.wikidata.org/prop/qualifier/>
PREFIX wikibase: <http://wikiba.se/ontology#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?company ?companyLabel ?logo ?rank ?logoStart ?countryLabel ?industryLabel ?founded WHERE {
  ?company wdt:P452 ?industry ;
           wdt:P17 ?country ;
           p:P154 ?logoStatement .
  ?logoStatement ps:P154 ?logo ;
                 wikibase:rank ?rank .
  FILTER(?rank != wikibase:DeprecatedRank)
  MINUS { ?logoStatement pq:P582 ?end }
  MINUS { ?company wdt:P576 ?dissolved }
  OPTIONAL { ?logoStatement pq:P580 ?logoStart }
  OPTIONAL { ?company wdt:P571 ?founded }
  OPTIONAL { ?company rdfs:label ?companyLabel . FILTER(LANG(?companyLabel) = "en") }
  OPTIONAL { ?country rdfs:label ?countryLabel . FILTER(LANG(?countryLabel) = "en") }
  OPTIONAL { ?industry rdfs:label ?industryLabel . FILTER(LANG(?industryLabel) = "en") }
}
```
**Response**: table with 40,570 rows

More than the number of 27,495 companies from before. Tons of duplicates then. Tons of cleaning up to do. Apparently this is called Row Explosion

Downloaded as "companies_raw.csv"

With this in hand, now I need to download the images of all companies.
Actually, it might be smarter to do some cleaning up on the csv file first, but I'm not sure how to clean up the 40k rows without risking losing information from my image downloads, so I'll download everything and start from there, even though it might not be optimal.

## Step B: Downloading all images

As far as I understand, this can be done with Python, so, although this is not part of the actual assessment (working with data), just the collection, I'll try to code it myself, using AI to help me study, understand, and research. If it proves to be too difficult, I'll use it to collect the data and then work on the assessment myself.

As there are 40k files I need to download, I'll probably download them at a small size. I'm thinking 250px x 250px.
Wikimedia stores them in .svg, so I'll have to convert to .png, as from what I've researched, for analysing colours with python, I'll need either .png or .jpeg, and .png preserves details better.

From James' Lecture on Re:Form on November 26th, I remember that we can use Wikimedia's API to download multiple images.
I also remember I need to provide my email to prove I'm a human doing this, but I couldn't replicate any of the process by memory.
I'll give that Colab Notebook a read and see if I understand what is going on.

Also, I learned that I can use notebooks from inside VSCode which is great. I'll create a new one to test my code.

### B-01: Downloading a single Logo

We had a Pandas class today, and I had already forgotten the alias we're supposed to use while importing pandas; googled it, it's pd

I had to learn about relative paths (using "..") to go back one layer of nesting, and how to instruct pandas to look at the csv I wanted it to. Got to see my csv in the notebook for the first time using 
```
pd.read_csv("../Data/companies_raw.csv").head()
```

Also learned how to index (is this the correct word?) an element inside a .csv using pd
after assigning the .csv to a variable, I can add the name of the column between [] to look only at it, and then use .iloc[] to choose a specific item in that column.

```
# example:
companies = pd.read_csv("../Data/companies_raw.csv")

companies["logo"].iloc[0]

# logo is one of my columns, [0] is the first item on it
```

Importantly; my column "logo" is the column that has the url for each logo on Wikimedia Commons; so by requesting it, I should get the logo no problem.
This is what I wrote to try it: 

```
import pandas as pd
```

```
pd.read_csv("../data/companies_raw.csv").head()
```

```
companies = pd.read_csv("../data/companies_raw.csv")

logo_url = companies["logo"].iloc[0]

import requests as req

req.get(logo_url)

```
**Response**: <Response [403]>

After Googling it, 403 means I was basically rejected access because I didn't ask correctly. This is where the Re:Form class comes in handy.

I copied this from James's notebook from the class, changing his email for mine:

```
# Wikimedia-compliant User-Agent format: <project> (<contact>) <version>
USER_AGENT = 'LogoGetter (contact: lucas.caldeira@lis.ac.uk) 1.0' #put your email here
```

Then after googling a little bit and comparing to James's notebook, this seemed like the next step, to see if my request goes through:

```
response = req.get(logo_url, headers={"User-Agent": USER_AGENT})
response.status_code
```
**Response**: 200

Nice, that worked. Now, to see the PNG, I had to get code from Stack Overflow, since we haven't covered anything like this in class:

```
# I got these lines of code from Stack Overflow
# https://stackoverflow.com/questions/63977849/recommended-way-to-download-images-in-python-requests

with open('file.png', 'wb') as f:
    f.write(response.content)
```
**Response**: Gave me "file.png" but doesn't show an image. 

The preview reads "An error occurred while loading the image." and then "Open in text editor". This leads me to believe the image is still a .svg file, which is basically plain text giving instructions to draw.

Opening it proves this; it starts with "<svg xmlns="http://www.w3.org/2000/svg" width="258" height="88" viewBox="0 0 258 88">""

I have no idea how to turn it into a .png; after asking AI, it seems I can just add "+ "?width=250"" to my Logo url address to turn it into a png with the desired width! So simple...

Whole section looks like this then:

```
import pandas as pd

companies = pd.read_csv("../data/companies_raw.csv")

logo_url = companies["logo"].iloc[0] + "?width=250"

import requests as req

# Wikimedia-compliant User-Agent format: <project> (<contact>) <version>
USER_AGENT = 'LogoGetter (contact: lucas.caldeira@lis.ac.uk) 1.0' #put your email here

response = req.get(logo_url, headers={"User-Agent": USER_AGENT})

print(response.status_code)

with open('file.png', 'wb') as f:
    f.write(response.content)

```
**Response**: 200 (+ new file.png)

YES! That worked! It printed 200 as my status code, and substituted my svg file with a new png file. The logo is for 5Y Capital, which is the first company on my CSV.
I definitely could have made it so it printed a better success message instead of just "200". I also need to figure out how to store images with the companies' names so they don't get mixed up, and also put up some sort of safeguard in place due to my Row Explosion; since there are likely many rows for a single company, I don't want them to delete each other; I want to retain information and then tweak this later.

## 12/12/2026

Life got a little in the way of this assessment, so I'm glad I wrote all of my notes here. I'm caught back to speed.

### B-02: Downloading multiple Logos

My idea here is to use a for loop and go through every row in the "logo" column, downloading all the png files as I go.
Maybe there's a simpler way to do this? Maybe something regarding doing operations for a whole column? I have no idea how to search for this though...

I asked AI for a hint and it told me to look up what pandas calls "Series"

That seems exactly right... it'll isolate the column I need. That's good.
Other than that, I still have 3 problems:

A- Naming images without mixing them up (so that I can match them later)
B- Protecting against Row Explosion (so that I don't end up with repeat images)
C- Sending the images to the right place (in my folder structure so that it's organized)

Does it even make sense for me to work with Series? I'll need to connect the spreadsheet to the logos later, won't I? but then again, if each logo file is named after the value in the 'logo' column, connecting them is easy, right? That sort of solves problem A.
If that's the case, it also solves B, because if two rows in the table point to the same image, the duplicates can be thrown out of my analysis; they're just two copies of the same object, right?

Problem C I think I can solve just by creating a variable and directing it to the correct path, like "LOGO_FOLDER = "../data/logos"

I'll try to solve these 3 and test for more logos

After like 35 minutes I landed on this for a test of a couple more logos:
```
import pandas as pd
import requests as req

# Wikimedia-compliant User-Agent format: <project> (<contact>) <version>
USER_AGENT = 'LogoGetter (contact: lucas.caldeira@lis.ac.uk) 1.0' #put your email here

LOGO_FOLDER = "../data/logos"

companies = pd.read_csv("../data/companies_raw.csv")

logos_urls = companies["logo"].iloc[0:3] + "?width=250"

for url in logos_urls:
    response = req.get(url, headers={"User-Agent": USER_AGENT})

print(response.status_code)

with open('file.png', 'wb') as f:
    f.write(response.content)
```
**Response**: 200 (+ new file.png)

I cleaned up the order of the file, keeping imports up top and variables being defined earlier as well.
I didn't address my problems, and honestly, I have no idea how.
Because of this, my new file.png replaced my old one (ironically, this one is of a company called "Winner"), and is still in the wrong location. I'll try to fix it tomorrow.

## 13/12/2026

I still need to figure out how to retain all logos at once, instead of replacing them.

### B-02: Downloading multiple Logos

I don't have a lot of time to work on this today; apparently I need something called OS to be able to not overwrite my images...
I've spent one hour looking at this and I'm scared I'm wasting my time with something that isn't part of the assessment.

Couldn't figure it out today.

## 14/12/2026

Same problem, still.

### B-02: Downloading multiple Logos

Ok, I think this is enough, I've spent another hour trying to figure out how to do it by myself, but it's clearly beyond the scope of our course and not part of the assessment. I don't even know what I don't know...
I'll ask Claude to write it for me and run it to get the logos and do my analysis on them.

```
# AI WRITTEN CODE:
# Logo downloader
import os
import time
import pandas as pd
import requests as req

# --- Settings ---
USER_AGENT = 'LogoGetter (contact: lucas.caldeira@lis.ac.uk) 1.0'
LOGO_FOLDER = "../data/logos/"
TEST_LIMIT = 20   # change to None to download everything

os.makedirs(LOGO_FOLDER, exist_ok=True)   # create the folder if it doesn't exist

# --- 1. Load the table and keep each logo address only once ---
companies = pd.read_csv("../data/companies_raw.csv")
logo_urls = pd.Series(companies["logo"].dropna().unique())
print("Rows in table:", len(companies))
print("Unique logos:", len(logo_urls))

# --- 2. Prepare download addresses and file paths for the whole column ---
download_urls = logo_urls + "?width=250"
file_names = logo_urls.str.split("/").str[-1].str.replace(".svg", ".png", regex=False)
file_paths = LOGO_FOLDER + file_names

if TEST_LIMIT is not None:
    download_urls = download_urls.head(TEST_LIMIT)
    file_paths = file_paths.head(TEST_LIMIT)

# --- 3. Download one by one (the only part that talks to the internet) ---
failures = []

for number, (url, path) in enumerate(zip(download_urls, file_paths), start=1):
    if os.path.exists(path):
        continue   # already downloaded, skip it

    try:
        response = req.get(url, headers={"User-Agent": USER_AGENT}, timeout=30)
        if response.status_code == 200:
            with open(path, "wb") as f:
                f.write(response.content)
        else:
            failures.append({"url": url, "reason": response.status_code})
    except Exception as error:
        failures.append({"url": url, "reason": str(error)})

    if number % 100 == 0:
        print(number, "processed...")
    time.sleep(1)   # be polite to Wikimedia

# --- 4. Report ---
print("Done. Failures:", len(failures))
pd.DataFrame(failures).to_csv("../data/logos_failed.csv", index=False)
```
**Response**:Rows in table: 40570
             Unique logos: 28005
             Done. Failures: 0

It worked great. I have 20 logos on my folder.
Two problems I can think of:
1- It took 36 seconds to do 20 Logos, so it will take ~50k seconds, about 14 hours, to do the whole thing. I could run it tonight, but what if it breaks as I sleep?
2- How much storage will this require in my computer?

I did some math, and it seems like the storage won't be a problem. The average size of the 20 downloaded logos is 9kb; x 28,000, we get a total size of 0.25GB. Manageable.
Also, after asking Claude, the code was apparently built to support failures halfway through!

Running it now!

## 15/12/2026

### B-02: Downloading multiple Logos

Yesterday's code finished running today at 14:00, with 133 failures out of 28 thousand logos.
I'll run it again to get these logos, as the code should skip logos it already got.
Looking at "logos_failed.csv", most errors were code 404 (Not Found); 403 (Forbidden) or Read timeouts. 404s won't change by rerunning; 403s might, depending on the cause of that specific request being rejected; Read Timeouts should work (maybe?), so I'll run it again.
What worries me though, is that, after further analysis, many files have "[Errno 63] File name too long", meaning the issue was while saving on my computer. These are important, as my theory is that it's brands with non-latin names that when converted become too long. 
I've manually verified 10 links and that does appear to be the case.
Since part of my analysis is geographical, it would skew the data to leave them out.

I will ask Claude to tweak its own code to account for this.

I've saved a copy of logos_failed.csv so it's not overwritten; Claude seems to have fixed it, by making it so if a name is too long, it gets shortened (it keeps the start of the name and adds a short unique code), and it is kept distinct using something called a Hash (I don't understand it right now), and the code will create another .csv matching logos to their new file names in case it's needed when I'm working!

This should fix it all, and get every logo that is possible to get; here's the code:

```
# Logo downloader v2 - written with AI
# Changes from v1: very long file names (mostly non-Latin brands) get a shortened
# name, timeout raised to 60s, and a lookup table links every logo to its file.
import os
import time
import hashlib
import pandas as pd
import requests as req

# --- Settings ---
USER_AGENT = 'LogoGetter (contact: lucas.caldeira@lis.ac.uk) 1.0'
LOGO_FOLDER = "../data/logos/"
MAX_NAME_BYTES = 200   # macOS allows 255; stay safely below it

os.makedirs(LOGO_FOLDER, exist_ok=True)


def make_file_name(logo_url):
    """Same rule as v1, but shortens names that are too long to save."""
    name = logo_url.split("/")[-1].replace(".svg", ".png")
    if len(name.encode("utf-8")) <= MAX_NAME_BYTES:
        return name   # short enough: identical to the first run
    extension = os.path.splitext(name)[1]                              # ".png", ".jpg"...
    code = hashlib.md5(logo_url.encode("utf-8")).hexdigest()[:10]     # unique short code
    return name[:60] + "_" + code + extension


# --- Load each logo address once ---
companies = pd.read_csv("../data/companies_raw.csv")
logo_urls = companies["logo"].dropna().unique()
print("Unique logos:", len(logo_urls))

# --- Go through every logo; only download the missing ones ---
lookup = []
failures = []

for number, url in enumerate(logo_urls, start=1):
    if number % 1000 == 0:
        print(number, "checked...")

    file_name = make_file_name(url)
    path = LOGO_FOLDER + file_name

    if not os.path.exists(path):
        try:
            response = req.get(url + "?width=250",
                               headers={"User-Agent": USER_AGENT}, timeout=60)
            if response.status_code == 200:
                with open(path, "wb") as f:
                    f.write(response.content)
            else:
                failures.append({"url": url, "reason": response.status_code})
        except Exception as error:
            failures.append({"url": url, "reason": str(error)})
        time.sleep(1)   # only pause after real downloads

    lookup.append({"logo": url,
                   "file_name": file_name,
                   "downloaded": os.path.exists(path)})

# --- Save results ---
pd.DataFrame(lookup).to_csv("../data/logo_files.csv", index=False)
pd.DataFrame(failures).to_csv("../data/logos_failed.csv", index=False)
print("Done. Failures:", len(failures))
```
It worked! only 74 failed this time, and 72 out of those were 404s, meaning the file simply isn't there. 2 were 500 (Internal Server Error). Since it's only 2 out of 28,000, I feel alright moving on.

58 logos were recovered from run 1 to run 2, and the total of files in my finder folder is 27,901; more than enough!

> **Update on 20/12/2026, after finishing the project:**  
> The downloaded number doesn't match exactly the finder folder number due to some sort of internal error. Possibly capital-letters issue. The affected logos make up less than 1% of the total, so it's ok.
By skimming the images manually to see what I'm working with, I found 10 instances of images that aren't logos; they're pictures of the company's HQ, a product shot, or some seemingly random image uploaded by the users. I'll need to find a way to filter this later...

I have all that I need for my dataset; time to work on it.


# Preparing Dataset

The actual human made part of the assignment

## 15/12/2026

## Step C: Cleaning up dataset

### C-01: Assessing dataset

First thing that comes to mind is to compare the spreadsheets I got to see if they match. I currently have "companies_raw.csv", which has the columns [company,companyLabel,logo,rank,logoStart,countryLabel,industryLabel,founded], and "logo_files.csv", which has the columns [logo,file_name,downloaded]

Let me look at them to identify exactly what each one is.

companies_raw.csv

  company = the link to access their page on Wikidata
  companyLabel = the company name
  logo = the company's logo url
  rank = a Wikidata classification that allows it to be tagged as the current logo amongst other options (Preferred), or as outdated (Deprecated), or have no tags (Normal)
  logoStart = When a company started being used (this is optional to fill; most logos don't have it)
  countryLabel = Country the company is from
  industryLabel = What industry the company belongs to
  founded = When a company was founded (again, optional, not too many companies have it)

logo_files.csv

  logo = the company's logo url, same as above
  file_name = the name of the logo png file on my computer
  downloaded = Boolean Value showing if the file was downloaded or not.

Ok, now I want to know if they match in size (rows), and how many blank spaces there are in each Column. Some columns being empty will invalidate that company in the data set, which seems to me like the first step in cleaning up. The same applies to any logo that wasn't downloaded (aka, if downloaded = False).

Pandas probably has tools for this, I'll google them.

Found this article (https://www.freecodecamp.org/news/pandas-count-rows-how-to-get-the-number-of-rows-in-a-dataframe/) which says using len() should give me the amount of rows; let's see.

I tried to follow the general structure of the article example:

```
import pandas as pd

Sheet1 = pd.read_csv("../data/companies_raw.csv")

print(len(Sheet1))
```
**Response**: 40570

Right, the number seemed familiar, so I looked through the Log here and found that this value is the one I had found when the Row Explosion happened. Good news is that the value matches exactly so this code above worked.

Now to check the other sheet (logo_files.csv)

```
import pandas as pd

Sheet1 = pd.read_csv("../data/companies_raw.csv")

print(len(Sheet1))

Sheet2 = pd.read_csv("../data/logo_files.csv")

print(len(Sheet2))
```
**Response**: 28005

Also seemed familiar. This is because some of Claude's code previously had already spit out:
  Rows in table: 40570
  Unique logos: 28005
  Done. Failures: 0

Logically, 40k is the rows in Sheet1, and 28k, the rows in Sheet2, as it focuses on just the images.
Though this is redundant in retrospect, I'm happy that the code worked.

Ok, then I need to see how many blanks there are in each column, to be able to trim it down, and then later deal with repeats.

by Googling, I remembered that it's standard to use "df" as a variable for pandas operations; it stands for DataFrame.

Apparently, I can use df.count() to tell me how many non-empty values there are in each column of my sheets. Trying that:
(found it here https://www.bambooweekly.com/pandas-count/)

```
print(sheet1.count())

print(sheet2.count())
```

**Response**:
```
company          40570
companyLabel     38390
logo             40570
rank             40570
logoStart         2274
countryLabel     40569
industryLabel    39722
founded          37941
dtype: int64
logo          28005
file_name     28005
downloaded    28005
dtype: int64
```


Ok, the companyLabel value tells me 2,180 rows don't have a usable name. If I end up using the names as the unique way to identify a company, these will have to go.

logoStart value being this low shows that with this dataset, I won't be able to do any relevant analysis time-wise.

I also know that I have ~74 logos which have downloaded = False inside logo_files.csv, which need to be removed.

And also the duplicates that cause the Row Explosion. Let me search to find how to check how many unique values in a column.

Apparently is df.nunique() (as per https://stackoverflow.com/questions/45759966/counting-unique-values-in-a-column-in-pandas-dataframe-like-in-qlik)

Trying it for myself: 

```
print(sheet1.nunique(company))

print(sheet1.nunique(companyLabel))
```
Got a name error back. Referencing Stack Overflow, I think the column name has to be a string.

```
print(sheet1.nunique("company"))

print(sheet1.nunique("companyLabel"))
```
Got an even bigger error back... Again, looking at the Stack Overflow reference to find my error

Ah, I misplaced the columns, it's supposed to be:

```
print(sheet1["company"].nunique())

print(sheet1["companyLabel"].nunique())
```
**Response**:
```
27397
25631
```
After some thinking, I have reached the conclusion that the better of the two columns for my analysis is "company". As I'm interested in distribution of logo colour, and each company's URL on Wikimedia works as a unique way to identify them. Even if they don't have a usable name (if it's not using english characters, or some other reason), being active and having a logo still makes it usable for my project. Also, no two distinct companies will have the same URL, but two different companies might share a name (if they are only registered nationally, in two distinct countries, for example). Therefore, to deal with the Row Explosion, I'll be using the "company" column.

### C-02: Cleaning dataset

Now that I've figured out what I need to remove from my dataset, I think it'd be smart to create a new Sheet, that merges the two, so that I don't have to do operations in both or keep track of discrepancies between them. Since they both share the "logo" column, this shouldn't be too hard. Also, the difference in row number shouldn't matter, as they come from the same dataset, I'll just need to clean up after joining and watch for duplicated instances.

Googling it, I found this: https://pandas.pydata.org/docs/reference/api/pandas.merge.html#pandas.merge; apparently I can use pd.merge(), and it can take so many different parameters which I have no idea how to read. I think I get how to input both dataframes in it. The first 4 parameters are "left" (first object to merge), "right" (second object to merge), "how" (the mode of merging, which I don't understand, but according to the article I'm referencing, "inner" is the default), "on" (the column they are merging on). Trying it:

```
sheet3 = pd.merge(sheet1, sheet2,"inner", "logo" )

print(sheet3.count())
```
**Response:**
```
company          40570
companyLabel     38390
logo             40570
rank             40570
logoStart         2274
countryLabel     40569
industryLabel    39722
founded          37941
file_name        40570
downloaded       40570
dtype: int64
```
Alright! Seems to have worked! Now to start properly cleaning up. Feels like the easiest one is to remove any Row that has downloaded = False. I know that on sheet2, there were 75, that couldn't download, but due to the merge with the sheet that had the Row Explosion, I'm expecting more than 75 removals.

## 15/12/2026

### C-02: Cleaning dataset

There has to be a way to check how many rows I'm going to remove before actually removing them, just so I know if it's working right.

Just looked it up, reading this article (https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.value_counts.html) apparently I can use df.value_counts(), which takes 5 parameters. I THINK I only need to worry about the first one (subset; what column is used), as the rest are more about sorting the results.

Trying it:

```
sheet3.value_counts("download")
```
Error. I think I might've misunderstood what subset stands for, let me give check again.

Also, on the page I'm reading for df.value_counts, there's a suggested link for df.drop_duplicates. Seems like it'll be useful to deal with Row Explosion, I'll keep it in mind for later.

Actually, after further reading, I just misplaced the where the Columns go in the code, same error as before. Good to know this seems consistent; I'll try to pay attention to it now. Trying again:

```
print(sheet3["download"].value_counts())
```

Nope, error again; I wrote the wrong name of the column, it's supposed to be "downloaded" not "download"...

```
print(sheet3["downloaded"].value_counts())
```
**Response:**
```
downloaded
True     40458
False      112
Name: count, dtype: int64
````
Nice! so 112 rows which need to be removed. Now let me google how to do that.

Same website as before has a guide on df.drop (https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.drop.html), but it seems that I'd need the row numbers to use it... not sure it's ideal. I'll keep looking.


Found an alternative that seems simpler: https://pandas.pydata.org/docs/getting_started/intro_tutorials/03_subset_data

In this, there's a section about "filtering specific rows from a dataframe", and this is the example code given: 

```
##The following is not my (Lucas Caldeira) code; just an example from the site above
#I’m interested in the passengers older than 35 years.

In [12]: above_35 = titanic[titanic["Age"] > 35]

In [13]: above_35.head()
Out[13]: 
    PassengerId  Survived  Pclass  ...     Fare Cabin Embarked
1             2         1       1  ...  71.2833   C85        C
6             7         0       1  ...  51.8625   E46        S
11           12         1       1  ...  26.5500  C103        S
13           14         0       3  ...  31.2750   NaN        S
15           16         1       2  ...  16.0000   NaN        S

[5 rows x 12 columns]

````

Let me try this on my own df:

````
#sheet3_1 is sheet3 without the rows that failed to download logos.

sheet3_1 = sheet3[sheet3["dowloaded"] = True]
````
Got an error back (SyntaxError: cannot assign to subscript here. Maybe you meant '==' instead of '='?)

That's exactly what I mean. Though I'm not sure why I need to write sheet3 twice, I'm just following the structure of the tutorial, hopefully it works; I also need to print the length to see if it worked!

```
# sheet3_1 is sheet3 without the rows that failed to download logos.

sheet3_1 = sheet3[sheet3["dowloaded"] == True]

print(len(sheet3_1))
```

Error again... why?
I feel so stupid... after reading the error 3 times I caught that I did a typo... "dowloaded" instead of "downloaded"..... 

Fixing it:

```
# sheet3_1 is sheet3 without the rows that failed to download logos.

sheet3_1 = sheet3[sheet3["downloaded"] == True]

print(len(sheet3_1))
````
**Response:** 40458

Nice, that matches the number that df.value_counts had output as the amount of rows with "True" values on the "downloaded" column.

I just realized that since I'm interested in where companies are from and their sector for my analysis, if they don't have a countryLabel and industryLabel value, I need to remove them as well. Looking for Pandas functions that do this.

On the same website, I found df.dropna() (https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.dropna.html); one of the parameter it takes is what column needs to be empty for the whole row to be removed. Seems to fit like a glove. Trying:

```
# sheet3_2 is sheet3 without the rows that failed to download logos, and w/o companies that have no country and industry tags

sheet3_2 = sheet3_1.dropna(subset=["countryLabel", "industryLabel"])

print(len(sheet3_2))
```
**Response:** 39613

Nice! This seems to be correct!

Now to look into what Row Explosion is exactly, what it is and how to fix it!

It took me a while to properly understand what actually happened in my data collection, but I believe I've got it now. Basically Wikidata allows for some fields to have multiple values for a type of information. For example, Compagnie Internationale des Wagons-Lits (https://www.wikidata.org/wiki/Q1121141) has both Belgium and France in its "country" field; or Winner Medical Co., Ltd. (http://www.wikidata.org/entity/Q106239020), which has two inception dates, one in 1991, and another in 2000.

When getting the data from Wikidata, these repeated values can't fit in a single row, so the database duplicates the row to retain the information. Out of my dataframe's columns (company, companyLabel, logo, rank, logoStart, countryLabel, industryLabel, founded, file_name, downloaded), only a few can cause this, and I have to think what each multiple value instance means for the project and how to deal with them appropriately.

As far as I understand, Wikidata won't allow a page to have 2 URLs (my company column) or 2 names (my companyLabel column), so these are not problematic. "file_name" can't possibly be duplicated because a computer won't allow 2 files with the same names inside the same folder. "downloaded" is irrelevant here. "founded" is irrelevant overall, I should clean the dataframe and remove that column as a whole actually. The function for this seems to be df.drop(), according to the website that I've been using a lot (https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.drop.html). Trying it here:

```
# sheet3_3 is sheet3 w/o failed downloads of logos, w/o companies that have no country and industry, and w/o the "founded" column

sheet3_3 = sheet3_2.drop(["founded"])

print(sheet3_3.count())
```

I got an error back. Spent 25 minutes trying to understand what was going on and couldn't. Had to ask AI. Apparently, this function assumes what I want to drop is a row unless I specify otherwise. This is the correct way to use it (I saw it in the article before, but thought it was written out for the reader to understand what it did...):

````
# sheet3_3 is sheet3 w/o failed downloads of logos, w/o companies that have no country and industry, and w/o the "founded" column

sheet3_3 = sheet3_2.drop(columns=["founded"])

print(sheet3_3.count())
````
**Response**:
````
company          39613
companyLabel     37596
logo             39613
rank             39613
logoStart         2238
countryLabel     39613
industryLabel    39613
file_name        39613
downloaded       39613
dtype: int64
````

Nice, it's better like this!

Turns out "logoStart" is also useless for the project, but is also a culprit of row explosion, as seen on the Winner Medical Co., Ltd. example above. I THINK if I also drop this column, I can probably find a function that deletes rows that are exact duplicates of each other. This would solve the case for the rows duplicated due to this field.

According to this article (https://www.geeksforgeeks.org/pandas/python-pandas-dataframe-drop_duplicates/), I can use df.drop_duplicates to achieve this! Trying it now:

```
# sheet3_5 is sheet3 w/o failed downloads of logos, w/o companies that have no country and industry, and w/o the "founded" and "logoStart" columns.

sheet3_4 = sheet3_3.drop(columns=["logoStart"])
sheet3_5 = sheet3_4.drop_duplicates()

print(sheet3_5.count())
```

**Response**:
````
company          37756
companyLabel     35811
logo             37756
rank             37756
countryLabel     37756
industryLabel    37756
file_name        37756
downloaded       37756
dtype: int64
````

Nice, it worked! I feel like my code is not optimal, and I feel kind of silly reassigning the variable name everytime I change anything, but I'm a firm believer that if it's stupid and it works it's not stupid. If it gets me to the end of the analysis I'm doing I'll take it!!

Ok, this leaves the 3 big culprits of the row explosion: "countryLabel", if a company has multiple country values; "industryLabel", if a company has multiple industry values, and "logo", if a company has multiple logos. I think for all of them the solution is a simplification. Since I cannot check manually, and with my skills, I have no way to solve this in a way that perfectly matches reality, I have to rely on simplifications. My first idea was that in Wikidata, the value that comes first is the most important. This is because, usually, when describing a company, it's standard to mention country of origin and main industry of operation. McDonald's, for example, has sold glasses in Brazil, but nobody would describe it as a Brazilian home goods company. It's founded in the USA, thus, American, and mainly sells burgers, thus food/restaurant industry.

Applying this logic: For "countryLabel", that means assuming the first country value is the country the company was founded in. For "industryLabel", that means assuming the first value is the core industry they operate in. For "logo" it's a little different, because the "rank" column gives us extra information. As mentioned before, "rank" is a Wikidata classification that allows a logo to be tagged as the current logo amongst other options (Preferred), as outdated (Deprecated), or have no tags (Normal). Deprecated logos have already been removed from the dataframe. So, for logos, if there is a logo tagged as "Preferred", that's the one being kept. If not, we follow the same assumption, but in reverse: the last logo uploaded should be the most recent one, as I'm assuming no need or desire to retroactively add an old version of a logo to a brand's page.

> **Update on 20/12/2026, after finishing the project:**  
> The "last logo uploaded" idea was never implemented: the code keeps Preferred first, otherwise the first row is kept.

I checked whether the order of values in Wikidata carries meaning; Wikibase's documentation states it does not, and query results have no guaranteed order. So keeping the first value is an arbitrary simplification, which I accept, as after extensive research I cannot find a way to properly fine-tune this data that matches my skill level. As I'm committing to this, I'll check how many of the companies are affected by this simplification.

## 16/12/2026

### C-03: Calculating Effects of Simplification


I think to count how many companies are affected, I can make new temporary dataframes, where I drop the columns that are unnecessary for the analysis, then drop duplicates so that I'm left with specific paired values, and then find a way to count how many different pairings a same company has. For example, If I drop everything but "company" and "countryLabel", I can drop duplicates, because if there were any, they would have been caused by multiple values in another column (there wouldn't be 2 rows of McDonald's paired with USA, for example, unless there were many values for another column causing this duplication). This allows me to isolate the variables that caused row explosion, and check how many companies out of my total appear more than once. By getting that number, I know what % of my dataframe is affected by my simplification.

I just need to figure out how to count how many of my "company" values repeat after dropping the duplicates. WAIT, I might be able to use value_counts() and then check for values that show up more than once!! I also have done a small python course in the past and think I remember how to make a counter; Let me try that:

```
sheetA = sheet3_5.drop(columns=["companyLabel", "logo", "rank", "industryLabel", "file_name", "downloaded"])

sheetA_1 = sheetA.drop_duplicates()

companies_countries = sheetA_1["company"].value_counts()

counter = 0 
for instance in companies_countries:
    if instance >= 2:
        counter = counter + 1

print(counter)
```
**Response:** 706

Nice!!! Now I need to transform this to percentage, might as well try it with python instead of doing it by hand:

```
sheetA = sheet3_5.drop(columns=["companyLabel", "logo", "rank", "industryLabel", "file_name", "downloaded"])

sheetA_1 = sheetA.drop_duplicates()

companies_countries = sheetA_1["company"].value_counts()

counter = 0 
for instance in companies_countries:
    if instance >= 2:
        counter = counter + 1

affected_c = counter

total_c = len(companies_countries)

percentage = affected_c / total_c * 100

print(percentage)
```
**Response:** 2.6322657619029863

Perfect! It's only 2.63% of my data that is affected by the simplification of choosing the first country value. 
Now to repeat it for "industryLabel" and "logo" (since I'm only figuring out the % affected, "logo" can get the same treatment here, no need to worry about "rank"):

```
sheetB = sheet3_5.drop(columns=["companyLabel", "logo", "rank", "countryLabel", "file_name", "downloaded"])

sheetB_1 = sheetB.drop_duplicates()

companies_industries = sheetB_1 ["company"].value_counts()

counter2 = 0
for instance in companies_industries:
    if instance >= 2:
        counter2 = counter2 + 1

affected_i = counter2

total_i = len(companies_industries)

percentage2 = affected_i / total_i * 100

print("affected by industries: " + percentage2)


sheetC = sheet3_5.drop(columns=["companyLabel", "industryLabel", "rank", "countryLabel", "file_name", "downloaded"])

sheetC_1 = sheetC.drop_duplicates()

companies_logos = sheetC_1 ["company"].value_counts()

counter3 = 0
for instance in companies_logos:
    if instance >= 2:
        counter3 = counter3 + 1

affected_l = counter3

total_l = len(companies_logos)

percentage3 = affected_l / total_l * 100

print("affected by logos: " + percentage3)
```
Got an error as a response, saying it can only concatenate a string (not a float) to a string on [print("affected by industries: " + percentage2)]; I remember this from somewhere, there's a basic function to turn a float into a string; it might be just str():

```
sheetB = sheet3_5.drop(columns=["companyLabel", "logo", "rank", "countryLabel", "file_name", "downloaded"])

sheetB_1 = sheetB.drop_duplicates()

companies_industries = sheetB_1 ["company"].value_counts()

counter2 = 0
for instance in companies_industries:
    if instance >= 2:
        counter2 = counter2 + 1

affected_i = counter2

total_i = len(companies_industries)

percentage2 = affected_i / total_i * 100

print("affected by industries: " + str(percentage2))


sheetC = sheet3_5.drop(columns=["companyLabel", "industryLabel", "rank", "countryLabel", "file_name", "downloaded"])

sheetC_1 = sheetC.drop_duplicates()

companies_logos = sheetC_1 ["company"].value_counts()

counter3 = 0
for instance in companies_logos:
    if instance >= 2:
        counter3 = counter3 + 1

affected_l = counter3

total_l = len(companies_logos)

percentage3 = affected_l / total_l * 100

print("affected by logos: " + str(percentage3))
```
**Response:**
````
affected by industries: 17.050072704224302
affected by logos: 4.891689347899034
````

Happy it worked! Not too happy with the 17.05% from the industry simplification, but I acknowledge it as a limitation due to my skills and choose to move on.

Companies with more than one value for:
Country: 2.63%
Industry: 17.05%
Logo: 4.89%

### C-02: Cleaning dataset

Now that I know the size of the compromise, I'll start doing the actual cleaning.

I looked for a very long time for a way to keep the "Preferred" rank for "groups" of duplicates that have them, and to just keep the first for groups that don't. Couldn't find a way to do this for HOURS. Then, came across this article, and I THINK I can apply it to my problem: https://www.statology.org/pandas-remove-duplicates-keep-max/

The key piece of information is this: 

```
df.sort_values('var2', ascending=False).drop_duplicates('var1').sort_index()
```
Here, the author sorts by values, but there must be a way to sort in reverse alphabetical order, which would put any logo ranked "Preferred" above "Normal" counterparts if a company has a preferred logo, but will just keep it as is if there isn't one tagged preferred. I think it'll work!!

After further reading, I believe df.sort_values() can sort in reverse alphabetical order on its own, as one of the parameters it takes is "Ascending"; if true, it will sort A-Z, if false, it should sort Z-A, putting Preferred on top of Normal ranked logos!! Also, I should use the parameter "kind = stable", as it will keep the ones that tie because they're all "Normal" Rank in the same position relative to each other.

This article helped tremendously: https://medium.com/@whyamit101/understanding-pandas-sort-values-with-basic-examples-e8e0f974d2c7
Also had to read this a couple of times to understand how to retain their order: https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.sort_values.html?googsrc=ai-uk

Trying it:

````
# sheet3_7 is sheet3 w/o failed downloads of logos, w/o companies that have no country and industry, w/o the "founded" and "logoStart" columns, and with resolved Row Explosions for "logo"

print(len(sheet3_5))

sheet3_6 = sheet3_5.sort_values(by="rank", ascending=False, kind="stable")


sheet3_7 = sheet3_6.drop_duplicates(subset="company", keep="first")

print(len(sheet3_7))
````
**Response:** 
````
37756
26821
````
I'm not sure that this worked properly... I was expecting a small reduction, instead I got a ~29% reduction, let me try to understand what happened...
WAIT! I think I might have accidently solved all 3 row explosion causes at once!!!!! I thought, for some reason that this would only drop duplicates that came from "logo" having multiple values, but the code didn't specify that, it got rid of all the dupes!!! And it kept the order of everything else except moving "Preferred" ranks to the top because of "kind = stable", which means it respects the simplification rule I had defined in the first place. THIS IS INCREDIBLE!!! I have to say, I was prepared to repeat part of this process for the other troublesome columns with multiple values, and feel capable of doing so, but doing it all at once was in fact quite lucky. I won't complain though!!!

So now I just want to drop and extra column ("downloaded") that is doing nothing and I think my dataset is properly cleaned!! I can save it as a new .csv!

```
#sheet_clean carries over all cleaning from previous steps, as well as dropping a useless column. It is ready for analysis!

sheet_clean = sheet3_7.drop(columns="downloaded")

sheet_clean.to_csv(path_or_buf="../data/")
```
**Response:** IsADirectoryError

Ah, after further reading it expects the file name on the path! That's on me.

```
#sheet_clean carries over all cleaning from previous steps, as well as dropping a useless column. It is ready for analysis!

sheet_clean = sheet3_7.drop(columns="downloaded")

sheet_clean.to_csv(path_or_buf="../data/companies_clean.csv")
```
This worked! Moving on!
Could also remove the "rank" column now, but it's not essential.

# Analysing Dataset

## 17/12/2026

## Step D: Colour Extraction

If I were to manually extract the colors for a variety of images (which obviously is not the case here, I'm merely using my Design background to try to figure out the steps of the process), I'd have to guarantee they have no background (a .jpeg turned into a .png will still have a coloured background, and a regular .png often has a solid background), or ignore the background color (this can be done by selecting the background color, on a corner for example, and removing/masking all pixels of that color in the image); then, I'd get the average color of a section of the logo if it had a single color. If it had more than a single color, I'd get the averages of each distinct color, which as a human, I can differentiate.

Of course, by batting an eye, anyone can tell what color a logo is, but since the computer doesn't inherently know, and it will have to map an extracted hex code to a color label like red green or blue.

After reading and researching, there are plenty of different categorizations used for bunching up multiple shades of colours into "buckets" (for example, aquamarine, light blue, navy blue, and royal blue are all shades of blue (the "bucket")). Two that really interested me are Berlin and Kay's Basic Color Terms and xkcd's Color Survey.

Berlin and Kay's Basic Color Terms is a theory that proposed that languages gain basic colour terms in a fairly fixed order, so the number of terms a language has predicts which ones it has. The theory itself is of no concern to this project, but the color labels in english are. The 11 basic color terms are: black, white, red, green, yellow, blue, brown, purple, pink, orange and gray. A version of the analysis that is broader can use these terms, and it might be better for more theoretical analyses.

Xkcd's Color Survey was a crowdsourced experiment that took place in 2010. It was organized by webcomic creator Randall Munroe, and it collected over 5 million color names from 222,500 different users. Users were shown images of colors and asked to name it. The main result is a compilation of the 954 colour names people used most often, each with the RGB value that best represents what people meant by it. This makes for a much better representation and analysis of how humans would categorize the color of a logo in the real world (https://xkcd.com/color/rgb/). Conveniently, the library matplotlib has the 954 xkcd colors built in, accessible via matplotlib.colors.XKCD_COLORS.

I now need to find a library that will allow me to: deal with transparent backgrounds without skewing data; ignore background colors; and get color average(s) from the logo.

I came across Colorgram (https://github.com/obskyr/colorgram.py), which seems great to get color averages, but I've found no information or function regarding transparency, and found users online asking the same thing, with one suggesting it's not able to deal with transparency, instead it counts the pixels as black/opaque, which would mess up my data. The suggested fix I came across was changing the background color to one that is really unique and not commonly seen in logos (basically like a chromakey), and removing that from the data afterwards. Sounds like it'd work, but maybe there's a simpler solution?

After further reading, I came across extcolors (https://pypi.org/project/extcolors/), which automatically ignores transparent pixels! Feels like a better fit. One problem with it is that it might be slower, but my small logo files shouldn't be too bad. This reminds me that before I start extracting the colors, I need to find a way to remove the downloaded images that aren't logos (like pictures of landscapes, HQs, products, etc). It makes me think of the lesson James Carney taught in Re:Form about image Entropy, but that was very complex... maybe I could just count how many colors it has? and if over an amount "x", I discard it?

OK, so I'm using both Berlin and Kay's Basic Color Terms and xkcd's Color Survey terms, I'm using extcolors as my color extraction library, and matplotlib for plotting later, as it's innately compatible with xkcd's colors. I just need to find a way to remove the non-logo images before.

> **Update on 20/12/2026, after finishing the project:**  
> Though this idea seemed good in the moment, the final project ended up plotting with regular pandas, as there was no need to use color in the plot. Also, Berlin and Kay's terms were the final terms, as the 11 buckets, and xkcd's survey was only consulted to get the RGB values that are commonly attributed to the color terms.

## Step D-01: Removing Non-Logo Images

My expectation is that the logo images will have very few colors: either a transparent or solid color background, and a limited color palette for the color itself. If I can find something that counts color, I can test it with a couple of random logos, and test it with the 10 images I found to be photographs, and see how the color count differs. By finding a safe threshold, I should be able to trim off the images that aren't actual logos.

I found this article (https://www.codecademy.com/resources/docs/pillow/image/getcolors) talking about pillow and the .getcolors() function. One of the first things the article says is about how you can set a "maxcolors" parameter, which is the max number of colors to return, and "if the number of colors in the image exceeds maxcolors, the method returns None.". This can be useful. If the photographs I want to remove return "None", it'll be very easy to drop them from the dataframe!

I also read this (https://www.geeksforgeeks.org/python/python-pil-getcolors-method/), which has an example using .convert, and looking into it, it converts the image into a specific color mode. That's a good way to guarantee all of my images are evaluated the same. RGBA seems like the best alternative, as it keeps transparency (the "A" is the alpha, or transparency, channel), and its RGB part matches the color mode of xkcd's color survey.

First, let me try with a couple of logos to see how it works. I chose a logo that has a transparent background and just green text:

```
from PIL import Image

test_im1 = Image.open("../data/logos/5Y%20Capital%20Logo.png").convert("RGBA")

colors_im1 = test_im1.getcolors(maxcolors=256)

print(colors_im1)
```
**Response**: None

Hmmm so there were more than 256 colors in this image. Interesting. To the naked eye it seems like just one: the green of the text. But I'm well aware that the edges of the text and slight variations of color and opacity can cause this number to explode. So I guess the next step is to try and find how many colors this simple logo has.

```
from PIL import Image

test_im1 = Image.open("../data/logos/5Y%20Capital%20Logo.png").convert("RGBA")

colors_im1 = test_im1.getcolors(maxcolors=1000)


print(len(colors_im1))
```
**Response:** 260

Ha, just over my first maxcolors value. Ok, let's try a couple of more complicated logos and see if they "fit" within maxcolors = 1000

````
# Second Logo test; this one has two colors instead of just one:
from PIL import Image

test_im1 = Image.open("../data/logos/Deppon%20Express%20Logo.png").convert("RGBA")

colors_im1 = test_im1.getcolors(maxcolors=1000)


print(len(colors_im1))
````
**Response:** 112

```
# Third Logo test; this one has two colors instead of just one:
from PIL import Image

test_im1 = Image.open("../data/logos/McDonald%27s%20with%20slogan%202020.png").convert("RGBA")

colors_im1 = test_im1.getcolors(maxcolors=1000)


print(len(colors_im1))
```
**Response:** 539

````
# Fourth Logo test; this one is complex, on a colored background:
from PIL import Image

test_im1 = Image.open("../data/logos/CIWL-Logo-bleu.jpg").convert("RGBA")

colors_im1 = test_im1.getcolors(maxcolors=1000)


print(len(colors_im1))
````
**Response:** TypeError

This one had too many colors; getcolors returned None (because there were more than 1,000), and then len(None) failed, since you can't count the length of nothing. After experimenting, I discovered it has 12k colors:

```
# Fourth Logo test; this one is complex, on a colored background:
from PIL import Image

test_im1 = Image.open("../data/logos/CIWL-Logo-bleu.jpg").convert("RGBA")

colors_im1 = test_im1.getcolors(maxcolors=20000)


print(len(colors_im1))
```
**Response:** 12894

```
# Fifth Logo test; this one is complex, and very old, it's a picture of the logo on some faded paper, not on a solid or transparent background; there shouldn't be logos that require a bigger maxcolors value than this

from PIL import Image

test_im1 = Image.open("../data/logos/1383272.Aschinger.jpg").convert("RGBA")

colors_im1 = test_im1.getcolors(maxcolors=40000)


print(len(colors_im1))
```
**Response:** 23799


I tested about 20 more. Consistently, logos are below 10,000 colors. Outliers like the fourth and fifth tests above exist, but they are very complex images that resemble photographs and are unusual for a standard logo. The ideal maxcolors value might be 10,000

This 10,000 threshold seems to make even more sense when you consider the tests of images that are actually photographs instead of logos, on the downloaded batch:

```
#Test of photo 1
from PIL import Image

test_im1 = Image.open("../data/logos/Romi.jpg").convert("RGBA")

colors_im1 = test_im1.getcolors(maxcolors=40000)


print(len(colors_im1))
```
**Response:** 13992
```
#Test of photo 2
from PIL import Image

test_im1 = Image.open("../data/logos/Reifenhauser%20group%20logo%20on%20wall.jpg").convert("RGBA")

colors_im1 = test_im1.getcolors(maxcolors=40000)


print(len(colors_im1))
```
**Response:** 30781
```
#Test of photo 3
from PIL import Image

test_im1 = Image.open("../data/logos/Blue%20Bottle%20Mint%20Plaza%20%2814764565700%29.jpg").convert("RGBA")

colors_im1 = test_im1.getcolors(maxcolors=40000)


print(len(colors_im1))
```
**Response:** 15896
```
#Test of photo 4
from PIL import Image

test_im1 = Image.open("../data/logos/Radio%20%C3%A0%20lampe%20Ducretet%201008054%20%28cropped%20logo%29.jpg").convert("RGBA")

colors_im1 = test_im1.getcolors(maxcolors=40000)


print(len(colors_im1))
```
**Response:** 14232

I searched manually until I found 10 more pictures instead of logos, and tested them all. All of them had more than 10000 colors. That will be the threshold. I recognize I'll be losing some edge cases, but given my skillset and the small sample of tests done, I believe the loss to be marginal.

I think the way to do this is in bulk for all my images is via the companies_clean.csv, using the file_name column to get the path to run the same process for all the images of the clean dataframe. Then, with the maxcolors set to = 10,000, if it returns "None", it will be considered a photo and later removed from the sheet, as its "logo" image is not a logo. If it is a logo, the return value will be a number between 0 and 10,000. I will need to save the return of each time this runs in the sheet in a new column, to match each value to its row, allowing me to clean up later.

Ok, writing this part of the code took almost 2 hours straight of thinking and being very focused. It felt very, very complicated for a beginner, and I ended up not taking notes as I went because I felt like if I stopped for anything I'd lose my train of thought. Here is the code, and I'll try my best to explain what I did:

```
# Function to go through all the images, get colors, and check if they're above or below the threshold

def count_colors(file_name):
    result = Image.open("../data/logos/" + file_name).convert("RGBA")
    result1 = result.getcolors(maxcolors=10000)
    return result1 is None

results = []

companies = pd.read_csv("../data/companies_clean.csv")

for row in companies["file_name"].head(100):
    results.append(count_colors(row))

print(results)
```
**Response:** 
```
[False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, True, False, False, False, False, False]
```
Basically, my function counts colors. It has the path structure to access the "logos" folder, but no specific file assigned from the beginning. This is a blank that is filled by calling the function. Then, it converts whatever file is accessed into RGBA color mode (as was done in my previous tests), and then counts different colors in the image, with the threshold being 10,000 (if above threshold, .getcolors returns "None"). Then, instead of returning the list of colors, or the length of the list of colors, the function checks if the output of the previous was "None", and returns a Boolean value. If True, getcolors returned None, meaning the image had more than 10,000 colors, and is considered not a logo, according to the established criteria.

I was very confused on how my function would get the filepath to each of the images, but looking at so many examples online, at some point, it just clicked. I realized my function was "empty", and to give it the information it needs I isolate my sheet as a variable, then I run the loop on the specific column of that sheet which has the information I want to fill my function with, and inside it, every pass calls the function.

In retrospect, it seems so obvious and easy, but solving this was extremely challenging, and properly understanding the logic and applying it on my own gave me a grasp of the logic I hadn't achieved before in class. I'm very proud of this one!

Now, to run it for every image:

```
# Function to go through all the images, get colours and store the return

def count_colors(file_name):
    result = Image.open("../data/logos/" + file_name).convert("RGBA")
    result1 = result.getcolors(maxcolors=10000)
    return result1 is None

results = []

companies = pd.read_csv("../data/companies_clean.csv")

for row in companies["file_name"]:
    results.append(count_colors(row))

```
**Response:** ValueError: Decompressed data too large for PngImagePlugin.MAX_TEXT_CHUNK

Isn't that just beautiful? after 2 hours of writing it and feeling so proud it just breaks and I have no idea why or what that means.

I'll look into it tomorrow.

## 18/12/2026

Looking into this problem, it seems like it's something Pillow does to protect against DoS attacks on servers running Pillow caused by "decompression bombs"; it triggers when a decompressed image is found to have too much metadata. I have no idea how to solve this, so I might have to make it so if the image causes an error, it prints out "error" instead of breaking the whole thing. I remember James mentioning that you can do in class, but will need to look up how to do it.

Found this: (https://www.freecodecamp.org/news/python-try-and-except-statements-how-to-handle-exceptions-in-python); it might be very easy to fix actually! Following the logic in the article, I came up with this, let's see if it works:

```
# Function to go through all the images, get colours and store the return

def count_colors(file_name):
    try:
        result = Image.open("../data/logos/" + file_name).convert("RGBA")
        result1 = result.getcolors(maxcolors=10000)
        return result1 is None
    except:
        return "error"

results = []

companies = pd.read_csv("../data/companies_clean.csv")

for row in companies["file_name"]:
    results.append(count_colors(row))

```
It got no response because I didn't ask for it to print anything out or give me (the user) a visual output, but it should have filled the list "results" with "False" if it's an image I'll consider a logo through my rule, "True" if it's considered a Photograph or not a logo to be more broad, or "error" if there was too much metadata in it and Pillow couldn't handle it.

Now I can add this to my list as a new column, then count how many rows are affected by this cleaning up (either because their value is "True" or "error"), and then cut the rows from the table. I think I can do all this in one go after all of the practice this project gave me:

```
# Attaches the results of the for loop to the dataframe, and checks how many of them are considered not logos or gave an error back. Then, drops the ones not considered logos, and saves it as a new sheet.

companies["results"] = results

affected_images = companies ["results"].value_counts()

print(affected_images)


companies_cleaner = companies[companies["results"] == False]

print(len(companies_cleaner))

companies_cleaner.to_csv(path_or_buf="../data/companies_cleaner.csv")

```
**Response:**
```
results
False    25974
True       845
error        2
Name: count, dtype: int64
25974
```

I'm actually really proud of this! By reusing bits of what I already wrote for this project, I was able to do this very quickly and without any errors!! The 2 printed values check out, the length "companies_cleaner" is the same as the amount of "results" with a "False" value!! Nice!!

Looking at the exported .csv, it's correct but a little polluted; there's a new column called "Unnamed: 0", which apparently is an index pandas gives the rows when saving as a csv; I can make it not be there by adding a parameter "index=False", and I can also drop the "rank" and "results" columns, which have fulfilled their duties. This is not mandatory obviously, but might as well do it. Changing the code above to:

```
# Attaches the results of the for loop to the dataframe, and checks how many of them are considered not logos or gave an error back. Then, drops the ones not considered logos, drops columns that have fulfilled their duty, and saves it as a new sheet.

companies["results"] = results

affected_images = companies ["results"].value_counts()

print(affected_images)


companies_cleaner = companies[companies["results"] == False]

print(len(companies_cleaner))

companies_cleaner2 = companies_cleaner.drop(columns=["rank", "results"])

companies_cleaner2.to_csv(path_or_buf="../data/companies_cleaner.csv", index=False)

```
Worked, but there's STILL a column named "Unnamed: 0", maybe it was from the other time I saved a .csv? That would make sense, as I did not add the parameter "index=False"; third time is the charm:

```
# Attaches the results of the for loop to the dataframe, and checks how many of them are considered not logos or gave an error back. Then, drops the ones not considered logos, drops columns that have fulfilled their duty, and saves it as a new sheet.

companies["results"] = results

affected_images = companies ["results"].value_counts()

print(affected_images)


companies_cleaner = companies[companies["results"] == False]

print(len(companies_cleaner))

companies_cleaner2 = companies_cleaner.drop(columns=["rank", "results", "Unnamed: 0"])

companies_cleaner2.to_csv(path_or_buf="../data/companies_cleaner.csv", index=False)

```

Perfect!! Now it looks great! We're done with this step!

## Step D-02: Extracting Colors Test

As a reminder, I'm using both Berlin and Kay's Basic Color Terms and xkcd's Color Survey terms, I'm using extcolors as my color extraction library, and matplotlib for plotting later, as it's innately compatible with xkcd's colors.

To start, I read the extcolors description and examples (https://pypi.org/project/extcolors/), let me play around with a logo and see if I can extract its colors:

```
# Trying to extract colors from one logo:

import extcolors

test_colors = Image.open("../data/logos/5Y%20Capital%20Logo.png").convert("RGBA")

colors, pixel_count = extcolors.extract_from_image(test_colors)

print(colors)
print(pixel_count)
```
**Response:**
```
[((0, 68, 54), 6047), ((0, 0, 0), 32), ((0, 128, 0), 31)]
21500
```
This is a really nice result! This is how to read the output: 

The output of "colors" is list of pairs, each listing one of the colors present in the image, and then how many pixels this color accounts for. The color is broken down into its RGB value, which goes from 0 to 255, with the three values held in parenthesis, and followed up immediately by how many pixels are that color. An example to make it clear: The color Black is represented by (0, 0, 0) in RGB values. If there was an image where it occupied 32 pixels, for example, it would be represented by ((0,0,0), 32), a pair composed of a triple for the RGB value + the number of pixels. This exact example is the second pair outputted in the example above. The first pair is ((0, 68, 54), 6047), which matches the dark green of the 5Y Capital logo.

[attach images of logo and screenshot I took of RGB color picker]

There are 32 black pixels, and 31 pixels of another shade of green, which probably occur due to what is called "boundary artifacts" or "edge noise" in graphic design. This is a phenomenon that causes unwanted, new colors to arise in images, where the subject meets the background. It is aggravated by quality loss and compression, and with images from Wikidata, it's expected. This can be dealt with by choosing a threshold: a percentage of the image that must be made up of a color to be considered a main color or accent color, otherwise it's discarded as noise.

The output of "pixel_count" is the total number of pixels on the image. It counts every pixel, even the transparent ones, ignored in "colors", so it is expected that this number is bigger than the number of pixels identified as colored (which in this case is 6110).

Now, I need to write the threshold rule to discard colors that occupy less than a certain percentage of pixels. But I don't think I can use pixel_count, as that counts transparent pixels and as such would make the actual colors of the logo seem way less present than they actually are (for example, the 5Y Capital logo above is, to the human eye, 100% dark green. However, this analysis would tell you it's only 28.12% (6047/21500) dark green, because it's mostly transparent pixels). So to calculate, I should add up the number of pixels occupied by each color, to give me a total of colored pixels, and then do my percentages on top of this (in the same example, total = 6110; dark green = 6047; 98.97% dark green). To do this I need to learn how to access only the second value of a pair; after reading this article (https://www.w3schools.com/python/python_tuples_access.asp) it might just be indexing like we learned in class, testing:

```
print(colors[0][1])
```
**Response:** 6047

Oh this is great!! Nice to know! Ok, let me try to get the pixel count for each color and add them all:

```
# Adding up the colored pixels from one logo:

px_dark_green = (colors[0][1])
px_black = (colors[1][1])
px_green = (colors[2][1])

total_px = px_dark_green + px_black + px_green

print(total_px)

dark_green_percent = px_dark_green / total_px  * 100

print(dark_green_percent)
```
**Response:**
```
6110
98.96890343698854
```
Nice!! OK, I get how to do it in individual steps, but I probably need to do it as a for loop or function to grab the second value of every pair in each logo.

I came up with this, I'm not sure it's optimal but it worked:

```
# Adding up the colored pixels from one logo, using for loop

colored_pixel_count = []

for color in colors:
    colored_pixel_count.append(color[1])

print(sum(colored_pixel_count))
```
I still need to calculate what % of this sum each color takes, and then only keep the ones bigger than x% (the arbitrary threshold value I need to define by some testing); let me try to calculate percentage:

```
# Adding up the colored pixels from one logo, using for loop

colored_pixel_count = []

for color in colors:
    colored_pixel_count.append(color[1])

sum(colored_pixel_count)

percentage_occupied = []

for color in colors:
    percentage_occupied.append(color[1] / colored_pixel_count * 100)

print(percentage_occupied)
```
**Response:**TypeError: unsupported operand type(s) for /: 'int' and 'list'

Googling this error, it tells me I'm trying to divide an integer by a list? Ah, duh. I did sum(colored_pixel_count) but didn't save it as a variable, so when I divide by colored_pixel_count later, I'm dividing by the list. Simple to solve: 

```
# Adding up the colored pixels from one logo, using for loop

colored_pixel_count = []

for color in colors:
    colored_pixel_count.append(color[1])


percentage_occupied = []

for color in colors:
    percentage_occupied.append(color[1] / sum(colored_pixel_count) * 100)

print(percentage_occupied)

```
**Response:** [98.96890343698854, 0.5237315875613748, 0.5073649754500819]

YES! Nice!! Ok this is working well! Now to try to incorporate a filter, that drops any color if below x percentage (I don't have the value yet, so I'm using 10% in my test just to check the logic works, then I can find the value later):

```
# Adding up the colored pixels from one logo using for loop, finding what percentage each color occupies, and removing colors from noise.

colored_pixel_count = []

for color in colors:
    colored_pixel_count.append(color[1])


percentage_occupied = []
logo_colors = []

for color in colors:
    percentage_occupied.append(color[1] / sum(colored_pixel_count) * 100)

    for percentage in percentage_occupied:
        if percentage >10:
            logo_colors.append(percentage)

print(percentage_occupied)
print(logo_colors)
```
**Response:** 
```
[98.96890343698854, 0.5237315875613748, 0.5073649754500819]
[98.96890343698854, 98.96890343698854, 98.96890343698854]
```
Hmm, not quite. I think I understand what happened but unsure how to fix it yet. My theory is that I told python that for every percentage value inside percentage_occupied, if percentage is bigger than 10, append percentage to logo_colors, but instead of interpreting that as relative for each value, it basically understood "for every value inside percentage_occupied, is any value is bigger than 10, print that value", so it repeats the value bigger than 10 3 times. I'm not blaming Python, obviously, I clearly used the wrong explanation to what I wanted but how to fix it?

I couldn't for the life of me figure out what was going on, or how to phrase it in broad python terms to find it on google, so I asked AI. Not to code for me, obviously, but to help me understand what was going on, and why was my desired result different from the result I had. It was just an indentation problem. I'm happy my code is structurally sound and the fix was simple:
```
# Adding up the colored pixels from one logo using for loop, finding what percentage each color occupies, and removing colors from noise.

colored_pixel_count = []

for color in colors:
    colored_pixel_count.append(color[1])


percentage_occupied = []
logo_colors = []

for color in colors:
    percentage_occupied.append(color[1] / sum(colored_pixel_count) * 100)

for percentage in percentage_occupied:
    if percentage >10:
        logo_colors.append(percentage)

print(percentage_occupied)
print(logo_colors)
```
**Response:** 
```
[98.96890343698854, 0.5237315875613748, 0.5073649754500819]
[98.96890343698854]
```
Now I need to tweak it so I don't lose the RGB values that match that percentage values, so that I can identify them on the next step. Maybe I can use a dictionary structure? pairing up a color's RGB value with its percentage? like {(0, 68, 54): 98.968903...}; I think it makes sense, and I should also round these percentages, googling it, I can just use round(answer, 2) (according to https://stackoverflow.com/questions/20457038/how-to-round-to-2-decimals-with-python). Attempt at building dictionary pairs.

Learned that dictionaries don't take .append(), trying .update() as an alternative, as seen here (https://www.geeksforgeeks.org/python/append-a-value-to-a-dictionary-python/):

```
# Adding up the colored pixels from one logo using for loop, finding what percentage each color occupies, and removing colors from noise.

colored_pixel_count = []

for color in colors:
    colored_pixel_count.append(color[1])

colored_pixel_count_total = sum(colored_pixel_count)


percentage_occupied = {}
logo_colors = {}

for color in colors:
    percentage_occupied.update({color[0] : (color[1] / colored_pixel_count_total * 100)})

print(percentage_occupied)

for percentage in percentage_occupied:
    if percentage >10:
        logo_colors.update(percentage)

print(percentage_occupied)
print(logo_colors)
```
**Response:**
```
{(0, 68, 54): 98.96890343698854, (0, 0, 0): 0.5237315875613748, (0, 128, 0): 0.5073649754500819}
TypeError: '>' not supported between instances of 'tuple' and 'int'
```
Honestly, I expected that error, as I figured the code wouldn't know whether to choose the key or the value of the dictionary to compare with >10. I'm happy the dictionary worked though. Apparently, it looks at the keys of a dictionary as a standard, but I can make it look at the values, without losing my keys by using dictionary.items(), as seen here (https://www.w3schools.com/python/python_dictionaries_loop.asp), and then here (https://stackoverflow.com/questions/25150502/python-loop-index-of-key-value-for-loop-when-using-items). Trying:

```
# Adding up the colored pixels from one logo using for loop, finding what percentage each color occupies, and removing colors from noise.

colored_pixel_count = []

for color in colors:
    colored_pixel_count.append(color[1])

colored_pixel_count_total = sum(colored_pixel_count)


percentage_occupied = {}
logo_colors = {}

for color in colors:
    percentage_occupied.update({color[0] : (color[1] / colored_pixel_count_total * 100)})


for color, percentage in percentage_occupied.items():
    if percentage > 10:
        logo_colors.update({color : percentage})

print(percentage_occupied)
print(logo_colors)

```
**Response:**
```
{(0, 68, 54): 98.96890343698854, (0, 0, 0): 0.5237315875613748, (0, 128, 0): 0.5073649754500819}
{(0, 68, 54): 98.96890343698854}
```
YES! Nice!!! I have to say, I'm getting quite a kick from solving these logical problems!! It does feel nice.

I believe it's working as it should. Let me run it for a test of like 20 logos and see how this filter of > 10 is interacting with the colors. I'll have to check manually, to cross reference if the colors that survive in "logo_colors" are the colors a human would identify in a logo. To do this in bulk, I might as well turn it into a function, incorporating what I learned from the previous function:

```
# Adding up the colored pixels from each logo, using for loop, finding what percentage each color occupies, and removing colors from noise.
import extcolors

def extract_and_filter_colors (file_name):
    try:
        test_colors = Image.open("../data/logos/" + file_name).convert("RGBA")
        colors, pixel_count = extcolors.extract_from_image(test_colors)


        colored_pixel_count = []

        for color in colors:
            colored_pixel_count.append(color[1])

        colored_pixel_count_total = sum(colored_pixel_count)


        percentage_occupied = {}
        logo_colors = {}

        for color in colors:
            percentage_occupied.update({color[0] : (color[1] / colored_pixel_count_total * 100)})


        for color, percentage in percentage_occupied.items():
            if percentage > 10:
                logo_colors.update({color : percentage})

        return logo_colors
    except:
        return "error"

companies = pd.read_csv("../data/companies_cleaner.csv")

logo_results = []

for row in companies["file_name"].head(20):
    logo_results.append(extract_and_filter_colors(row))


print(logo_results)

```
**Response:**
```
[{(219, 0, 7): 80.28912276505412, (255, 188, 13): 12.823656042576093}, {(255, 255, 255): 73.26, (0, 74, 132): 20.424999999999997}, {(0, 79, 158): 51.466514583672804, (0, 147, 202): 30.9516050187388, (255, 255, 255): 17.247840964640705}, {(0, 109, 176): 99.73330100618257}, {(253, 219, 48): 71.62151732654164, (0, 0, 0): 23.686038434822876}, {(4, 30, 65): 99.66405375139978}, {(0, 78, 145): 99.53800298062593}, {(62, 61, 64): 76.88607041329543, (0, 126, 193): 23.04832713754647}, {(0, 0, 0): 100.0}, {(0, 157, 108): 80.27597402597402, (0, 56, 113): 18.847402597402596}, {(0, 64, 119): 93.66643209007741}, {(0, 0, 0): 100.0}, {(0, 87, 183): 99.77138018628281}, {(0, 0, 0): 100.0}, {(23, 80, 157): 99.4322092222987}, {(0, 0, 0): 100.0}, {(126, 12, 110): 89.19824121466112, (255, 255, 255): 10.269314005015286}, {(22, 114, 176): 49.6, (255, 255, 255): 45.69756097560976}, {(0, 170, 19): 73.33802321491383, (29, 37, 45): 26.486106225817796}, {(0, 144, 226): 81.87029738445003}]
```
I'm REALLY proud of this block of code. It took some time to get to work, and I had to try changing little bits and pieces, forgot a couple of colons, but as they were very minute fixes that had already come up before someplace else in the project, I didn't even bother pasting every small tweak to this log.

Now for every one of these 20 logos, I need to manually check if all the logo colors were retained (and no other colors) by: 1) opening the logo file from companies_cleaner.csv (since I used the .head function, it'll be the first 20); 2) inputting the RGB colors from the response for that specific logo into google's RGB color picker and seeing if they match the logo colors; and 3) checking if no accent colors lack an entry in logo_results.

If all (and no more than) the actual logo colors are present, and it all matches, I'm confident with moving forward with my filter being >10; if not, I'll tweak it to accommodate.

After manually checking, 16/20 had no issues whatsoever, and nothing worth mentioning; worked exactly as it should have. 4 of them need a closer look.

The first 3 are related: 2 of them have a white background, and therefore had white as one of their predominant logo colors, and the 3rd has a dark fuchsia background, with a white logo. Having worked with branding for years, it is not industry standard to count a white background as a logo color, so these cases need removal (as I had mentioned before, and in all honesty, forgotten about up until now); however, a white logo applied on a fuchsia background is a type of application often called a "negative", where you apply a white or black logo over a solid brand-coloured background. In this case, the fuchsia very much counts as a color of the logo.

![white background](report_imgs/Westermo-logo-2020.png) ;  ![alt text](report_imgs/ZPAV_logo.png)

(White background/positive application; dark fuchsia background/negative application)

To solve this, I can either find a way to detect if a corner pixel is white or black (the usual basic backgrounds I'd like to remove), and if it is, disregard white as a color for that logo. This does sound complicated to do but maybe there's an easy way to implement it. Or, I can simply create a rule, that if after extracting the colors, white is found, it gets dropped unless it's the only color. This would work because no proper transparent PNG would have white on it unless it was a logo that is just white. White is the standard color of most materials and mediums we design for, so usually if a logo has a "white" part, you leave it transparent, with very very rare exceptions where there are minute white details, but you wouldn't think of the logos as having "white accents". Think Domino's logo; the pips of the domino tile are white, to avoid whatever color it applied over to bleed through the holes, but when describing Domino's color palette and brand identity, one wouldn't include white. It serves a functional purpose only. Brands do have white variations of their logos, and in some rare cases, might use it as their main logo (which is why the program wouldn't throw away white if it's the only color), though it's usually a "negative" application, as mentioned before, with the colored background being the more striking and memorable brand color.

> **Update on 20/12/2026, after finishing the project:**  
> This rule was later updated. It ended up being the base of the final rule: white, black and grey were all excluded due to being achromatic.

The last of the 4 logos that is worth mentioning is, coincidentally, the Domino's logo, which has a red highlight that was discarded, meaning the >10 filter is too high.

![alt text](report_imgs/Dominos_logo.png)

Tried a filter of 7 instead of 10, it worked! It changed nothing on the other logos, but included red for Domino's. The only downside is that it also included white, but I'll be dropping white later anyways so this is ok. 

Testing with 20 more images:

```

# Adding up the colored pixels from each logo, using for loop, finding what percentage each color occupies, and removing colors from noise; test 2
import extcolors

def extract_and_filter_colors (file_name):
    try:
        test_colors = Image.open("../data/logos/" + file_name).convert("RGBA")
        colors, pixel_count = extcolors.extract_from_image(test_colors)


        colored_pixel_count = []

        for color in colors:
            colored_pixel_count.append(color[1])

        colored_pixel_count_total = sum(colored_pixel_count)


        percentage_occupied = {}
        logo_colors = {}

        for color in colors:
            percentage_occupied.update({color[0] : (color[1] / colored_pixel_count_total * 100)})


        for color, percentage in percentage_occupied.items():
            if percentage > 7:
                logo_colors.update({color : percentage})

        return logo_colors
    except:
        return "error"

companies = pd.read_csv("../data/companies_cleaner.csv")

logo_results = []

for row in companies["file_name"].tail(20):
    logo_results.append(extract_and_filter_colors(row))


print(logo_results)

```
**Response:** 

```
[{(3, 79, 158): 98.94537587885344}, {(225, 0, 42): 68.3269393328565, (238, 118, 2): 31.67306066714351}, {(107, 107, 107): 58.64121870075293, (165, 0, 52): 34.547364734722464}, {(112, 111, 111): 77.49469214437367, (173, 0, 42): 18.13770094024871}, {(0, 40, 170): 99.91652754590984}, {(33, 71, 104): 100.0}, {(0, 120, 81): 75.01730103806227, (240, 131, 30): 24.463667820069205}, {(243, 119, 31): 37.0768, (255, 255, 255): 34.1216, (0, 0, 0): 26.9232}, {(255, 255, 255): 82.87529411764706, (19, 78, 144): 12.230588235294118}, {(54, 53, 52): 59.72183588317107, (143, 212, 0): 40.27816411682893}, {(0, 61, 111): 100.0}, {(116, 40, 40): 99.23418803418804}, {(9, 9, 9): 100.0}, {(0, 0, 0): 90.75226747287924, (209, 84, 0): 8.767561799751022}, {(252, 254, 251): 75.44158415841584, (68, 82, 91): 12.578217821782179, (228, 2, 52): 9.857425742574257}, {(0, 0, 0): 100.0}, {(255, 255, 255): 66.22222222222223, (189, 30, 48): 30.865900383141764}, {(46, 178, 145): 74.45588235294117, (255, 255, 255): 25.5}, {(189, 29, 29): 26.779661016949152, (41, 41, 41): 26.188613646240768, (37, 159, 165): 14.932637983485442, (238, 183, 49): 14.897870491090831, (78, 104, 155): 14.724033029117775}, {(0, 71, 101): 89.23998590391167, (242, 207, 21): 9.608833548690239}]
```
Nice!! This worked better! Out of the 20, all worked, with only 3 worth mentioning: 2 have white backgrounds that need removing (as discussed previously), and 1 has a gray highlight that wasn't picked up. I just realized that instead of guessing the adequate filter by trial and error, I can just look at the 40 logos I ran the code for, and find the adequate threshold by identifying the percentage filled by actual logo colors vs "junk". This logo with the gray highlight in particular is my edge case so far, and its color composition is ({(255, 255, 255): 82.87529411764706, (19, 78, 144): 12.230588235294118}), adding up these two percentage values, there's only ~4.9% of the pixels being unaccounted for. So, if I set the threshold to >4, it should add the gray highlight in. Then after this, I just need to check if none of the other 39 add in any unwanted noise as a color with this new lower value. There's definitely a way to do this with coding, but I have no idea how, and since I already checked it all manually, it'll be easy to see if there are any new unwanted values in them. I'm expecting some of them to now include white, as it's the most common color remaining after a bad background removal. This doesn't matter, as we're dropping white later. The problem is if there's new colors.

> **Update on 20/12/2026, after finishing the project:**  
> Later, this example ended up not mattering, as grey was discarded anyways. But the 4% threshold still holds, as it kept all the noise out, and caught real chromatic accents like Tedom's dark red.

Got the results for both and checked manually. Seems this will work! Only 2 logos changed results, one is an issue I'll have to accept, the other was an oversight by me:

![McDonald's Logo](report_imgs/McDonalds_logo.png)

The McDonald's Logo that I have, after all the cleaning up is the version with their slogan written in black beneath it. With a filter of >4, it outputs black as one of its colors. I'll have to embrace this as an artifact of my dataframe and filtering choices, as this is the logo that was downloaded from wikidata and survived all of the filtering decisions.

![Tedom Logo](report_imgs/Tedom_logo.jpg)

The Tedom Logo has a dark red accent part, which reads Yanmar Group, originally, I thought it was ok to leave it out, as the main color of the Logo itself is blue, but after looking at it again, I do think it should be included, so I'm glad the new threshold does so. This was an oversight on my part!

Alright! This seems to be the adequate threshold, and as such the core structure of this step is done, I just need to remove the black and white backgrounds, and then I can extract colors from every logo.

## 19/12/2026

## Step D-03: Removing Black and White Backgrounds

> **Update on 20/12/2026, after finishing the project:**  
> This approach was abandoned halfway through, as it proved too difficult for my level of coding. Excluding all achromatic colours was the final decision, and is at the end of this step.

I believe the easiest way to follow my rule for white removal is to remove it after I've named the colors, because it will be so easy to check if one of the values is "white", and drop it if it's not the only value.

Black is another story. It's very commonly used in logos, as a main or an accent color, so I can't use the same trick. I think in this case I need to do my idea of detecting the color of a corner, and if it's black, I drop it from the list (except if it's the only color).

Researching how to do this, I found im.getpixel(coordinate), which gives me the value of the selected pixel. Found out about it here (https://www.geeksforgeeks.org/python/python-pil-getpixel-method/), and understood it properly here (https://www.codecademy.com/resources/docs/pillow/image/getpixel).

If I use im.getpixel((0, 0)), it gives me a corner's value. 

I thought of calling this mid function, then keeping my function the same, except at the end, where if it identifies the corner is black, it uses .pop or del() to remove the black background. The problem is that it won't always be "pure" black (0, 0, 0), but maybe I can list all of the values or give python a range.

I couldn't find a way to do this, so I asked AI for a hint to help me. It told me that I can break up my RGBA values into separate variables and then compare them to set my range. Honestly, it's similar to what I did when I separated the variables in "for color, percentage in percentage_occupied.items():", so maybe I could've figured it out, but I was very stuck. Anyway, with that hint and the structure of my idea, I started writing this, but it got too complex, I'm fully lost in my own logic, so I feel like this is beyond my coding capabilities, especially for a first project:

```
# Incomplete code, attempting to drop black backgrounds

def extract_and_filter_colors (file_name):
    try:
        test_colors = Image.open("../data/logos/" + file_name).convert("RGBA")
        colors, pixel_count = extcolors.extract_from_image(test_colors)


        colored_pixel_count = []

        for color in colors:
            colored_pixel_count.append(color[1])

        colored_pixel_count_total = sum(colored_pixel_count)


        corner_color = test_colors.getpixel((0, 0))
        r, g, b, a = corner_color
        if r <= 50 and g <= 50 and b <=5 0 and a == 250:
            corner_is_black = True   
        else:
            corner_is_black = False    


        percentage_occupied = {}
        logo_colors = {}

        for color in colors:
            percentage_occupied.update({color[0] : (color[1] / colored_pixel_count_total * 100)})


        for color, percentage in percentage_occupied.items():
            if percentage > 4:
                logo_colors.update({color : percentage})

        if len(logo_colors) > 1:

            if corner_is_black == True:
                for color, percentage in logo_colors:
                    r1, g1, b1, a1 = color 
                    if r < 50 and g <50 and b <50:
                        logo_colors.pop(color)
                        



                
            

        return logo_colors
    except:
        return "error"

companies = pd.read_csv("../data/companies_cleaner.csv")

logo_results = []

for row in companies["file_name"].head(20):
    logo_results.append(extract_and_filter_colors(row))


print(logo_results)

```
I bit off more than I could chew. I don't feel capable of doing this without assistance and that's ok. Let me drop this idea of removing black backgrounds. Instead, I raise a new proposition, and an argument for it:

Drop black and white entirely, after giving the colors names. They get dropped from any logo where they show up as accents, or main colors, and if they're the only color, the logo gets dropped entirely. This is due to a limitation in coding skill, but it also makes for an interesting pivot on the project: focusing solely on chromatic values. These are the actual colors, not lack of (black) or mix of all (white) or anything in between (gray) in classic additive color theory (light, not ink). The chromatic colors are the ones that have the most color psychology discussion and associations, and, from a design point of view, basically all logos are expected to have a black and a white variant, and the interest of the project lies in the choices of color, the arbitrary choices of color to represent a company. If every logo has a black and white variation, using it gives no room for comparison between the actual color picks. Removing them makes for a more interesting data set when comparing color by industry, by country, and an industry's main colors with its stereotypes. Of course, this may very well be a convenient reframe I've found valid because of dissonance reduction, but I still believe it makes for a good project.

## Step D-04: Extracting colors from all logos

I just need to run my previous function that worked for 20 logos for all of them:

```
# Adding up the colored pixels from each logo, using for loop, finding what percentage each color occupies, and removing colors from noise; ALL LOGOS
import extcolors

def extract_and_filter_colors (file_name):
    try:
        test_colors = Image.open("../data/logos/" + file_name).convert("RGBA")
        colors, pixel_count = extcolors.extract_from_image(test_colors)


        colored_pixel_count = []

        for color in colors:
            colored_pixel_count.append(color[1])

        colored_pixel_count_total = sum(colored_pixel_count)


        percentage_occupied = {}
        logo_colors = {}

        for color in colors:
            percentage_occupied.update({color[0] : (color[1] / colored_pixel_count_total * 100)})


        for color, percentage in percentage_occupied.items():
            if percentage > 4:
                logo_colors.update({color : percentage})

        return logo_colors
    except:
        return "error"

companies = pd.read_csv("../data/companies_cleaner.csv")

logo_results = []

for row in companies["file_name"]:
    logo_results.append(extract_and_filter_colors(row))

```
```
print(len(logo_results))
```
**Response:** 25974

Nice! Exactly the expected number! Now I can append it to the list, and using an example I saw in this discussion (https://stackoverflow.com/questions/35277075/python-pandas-counting-the-occurrences-of-a-specific-value), check how many errors there are:

````
companies = pd.read_csv("../data/companies_cleaner.csv")

companies["colors"] = logo_results

print((companies["colors"] == "error").sum())

````
**Response:** 0

Perfect. Moving on! 

## Step D-05: Assigning names to the RGB values

Now, as discussed previously, we need to put the colors into "buckets". Berlin and Kay propose 11 terms, and using the xkcd survey, we can equate each term to a hexcode, and then transform each hexcode into RGB values, which will be used as references for the colors. 
```
Mapping out colors to compare with extracted RGB values from logos

Berlin & Kay's terms            Hex code (from xkcd survey)             RGB value
black                           #000000                               rgb(0, 0, 0)
white                           #ffffff                               rgb(255, 255, 255)
red                             #e50000                               rgb(229, 0, 0)
green                           #15b01a                               rgb(21, 176, 26)             
yellow                          #ffff14                               rgb(255, 255, 20)
blue                            #0343df                               rgb(3, 67, 223)
brown                           #653700                               rgb(101, 55, 0)
purple                          #7e1e9c                               rgb(126, 30, 156)
pink                            #ff81c0                               rgb(255, 129, 192)
orange                          #f97306                               rgb(249, 115, 6)
gray                            #929591                               rgb(146, 149, 145)

sources:

https://en.wikipedia.org/wiki/Basic_Color_Terms (to get the terms)
https://xkcd.com/color/rgb.txt (to get the hex matching each term)
https://htmlcolorcodes.com/hex-to-rgb/ (to convert hex to RGB)
```
A color is just a point in a color map basically, defined by 3 values (can be thought of as x y and z axes, that go from 0 to 255) and moving the values up and down changes its coordinates. Knowing this and having the RGB values in hand, I think I can, for all extracted logo colors, mathematically calculate the closest of the values above. I think I can use math.dist(), as seen here https://www.w3schools.com/python/ref_math_dist.asp; trying:

```
import math

all_color_terms = {"black" : (0, 0, 0),
"white" : (255, 255, 255),
"red" : (229, 0, 0),
"green" : (21, 176, 26), 
"yellow" : (255, 255, 20),
"blue" : (3, 67, 223),
"brown" : (101, 55, 0),
"purple" : (126, 30, 156),
"pink" : (255, 129, 192),
"orange" : (249, 115, 6),
"gray" : (146, 149, 145)
}



colors_of_logos = companies["colors"]

for colors in colors_of_logos.head(3):
    for color, percentage in colors.items():

        all_distances = {}

        for color_of_term, RGB_value_of_term in all_color_terms.items():
            distance_to_term = math.dist(color, RGB_value_of_term)
            all_distances.update({color_of_term : distance_to_term})

        color_term = min(all_distances, key=all_distances.get)
        print(color, color_term)

```
**Response:**
```
(219, 0, 7) red
(255, 188, 13) yellow
(0, 0, 0) black
(255, 255, 255) white
(0, 74, 132) blue
(126, 14, 36) brown
(0, 79, 158) blue
(0, 147, 202) blue
(255, 255, 255) white
```


This is the one block of code where I made the most amount of silly mistakes, forgetting punctuation and mixing up things I have already gotten right many times before.
Eventually, got it to work. Now I just need to create another dictionary to store this information for each logo. Since I'll be storing them as key-value pairs, and I now only have 11 possible terms, instead of all of the different RGB values, surely some logos will end up with repeat keys (a logo with two shades of blue, for example), which would override the first pair, if I remember correctly from class. I found this page, which has an example on adding instances to a dictionary value: (https://runestone.academy/ns/books/published/py4e-int/dictionaries/dictionarycounters.html), then just translated that into my percentages:

```
import math

all_color_terms = {"black" : (0, 0, 0),
"white" : (255, 255, 255),
"red" : (229, 0, 0),
"green" : (21, 176, 26), 
"yellow" : (255, 255, 20),
"blue" : (3, 67, 223),
"brown" : (101, 55, 0),
"purple" : (126, 30, 156),
"pink" : (255, 129, 192),
"orange" : (249, 115, 6),
"gray" : (146, 149, 145)
}


colors_of_logos = companies["colors"]

terms_and_percentages = []

for colors in colors_of_logos.head(3):

    color_terms_of_logo = {}

    for color, percentage in colors.items():

        all_distances = {}

        for color_of_term, RGB_value_of_term in all_color_terms.items():
            distance_to_term = math.dist(color, RGB_value_of_term)
            all_distances.update({color_of_term : distance_to_term})

        color_term = min(all_distances, key=all_distances.get)
        if color_term not in color_terms_of_logo: 
            color_terms_of_logo[color_term] = percentage
        else:
            color_terms_of_logo[color_term] = color_terms_of_logo[color_term] + percentage

    terms_and_percentages.append(color_terms_of_logo)

print(terms_and_percentages)
```
**Response:** 
```
[{'red': 80.28912276505412, 'yellow': 12.823656042576093, 'black': 6.712312384141601}, {'white': 73.26, 'blue': 20.424999999999997, 'brown': 4.255}, {'blue': 82.41811960241161, 'white': 17.247840964640705}]
```
Nice!! It works! The only problem is that in the second logo, the program is giving back "brown", where a human would probably say dark red. I guess that shade of red is mathematically closer to brown than red, which is a limitation of this project and of the small amount of color terms used. The trade off is that with too many terms, it'd be difficult to find patterns, as some of the colors would be used very few times, maybe never. This more generalized approach, though much less precise, allows for a bigger general comparison.

Running it for all logos now:
```
import math

all_color_terms = {"black" : (0, 0, 0),
"white" : (255, 255, 255),
"red" : (229, 0, 0),
"green" : (21, 176, 26), 
"yellow" : (255, 255, 20),
"blue" : (3, 67, 223),
"brown" : (101, 55, 0),
"purple" : (126, 30, 156),
"pink" : (255, 129, 192),
"orange" : (249, 115, 6),
"gray" : (146, 149, 145)
}


colors_of_logos = companies["colors"]

terms_and_percentages = []

for colors in colors_of_logos:

    color_terms_of_logo = {}

    for color, percentage in colors.items():

        all_distances = {}

        for color_of_term, RGB_value_of_term in all_color_terms.items():
            distance_to_term = math.dist(color, RGB_value_of_term)
            all_distances.update({color_of_term : distance_to_term})

        color_term = min(all_distances, key=all_distances.get)
        if color_term not in color_terms_of_logo: 
            color_terms_of_logo[color_term] = percentage
        else:
            color_terms_of_logo[color_term] = color_terms_of_logo[color_term] + percentage

    terms_and_percentages.append(color_terms_of_logo)

print(len(terms_and_percentages))

companies["colors_names"] = terms_and_percentages
```
**Response:** 25974

Seems to have worked. Now to drop the achromatics (black, white, gray):

```
terms_and_percentages = companies["colors_names"]

terms_to_remove = ["black", "white", "gray"]

for row in terms_and_percentages.head(10):

    for term in terms_to_remove:
        row.pop(term)

    print(row)
```

**Response:** KeyError: 'black'

I got this KeyError, and apparently, looking into it, this happens because my code tried to pop a term out that wasn't there, so, according to this (https://www.codeworlds.com/en/docs/python/dict-pop), I can just add a second argument to pop() as "None" and it should work! Trying:

```
terms_and_percentages = companies["colors_names"]

terms_to_remove = ["black", "white", "gray"]

for row in terms_and_percentages.head(10):

    for term in terms_to_remove:
        row.pop(term, None)

    print(row)
```
**Response:**
```
{'red': 80.28912276505412, 'yellow': 12.823656042576093}
{'blue': 20.424999999999997, 'brown': 4.255}
{'blue': 82.41811960241161}
{'blue': 99.73330100618257}
{'yellow': 71.62151732654164}
{}
{'blue': 99.53800298062593}
{'brown': 76.88607041329543, 'blue': 23.04832713754647}
{}
{'green': 80.27597402597402, 'blue': 18.847402597402596}
```

Nice!! As expected, no more white black or gray. Also, as expected, there's two entries that became empty. These will be removed on the next step, leaving us with just chromatic values to analyze!

```
# Counting how many empty cells and dropping them

how_many_colors_in_row = []

for row in terms_and_percentages:
    how_many_colors_in_row.append(len(row))


companies["number_of_colors"] = how_many_colors_in_row

print(len(companies))

print(companies["number_of_colors"].value_counts())

companies_for_analysis = companies[companies["number_of_colors"] > 0]

print(len(companies_for_analysis)) 
```
**Response:**
```
25974
number_of_colors
1    13684
0     7199
2     4250
3      654
4      141
5       40
6        6
Name: count, dtype: int64
18775
```
Perfect! 18775 is still a great number of logos to analyze! This step is done!

> **Update on 20/12/2026, after finishing the project:**  
> The number of logos dropped from 25,974 to 18,775. That's 7,199 logos dropped; 27.7% of the database. Though this is a significant amount, it probably stems from 2 compounding effects, which are impossible to verify in this project:
>
> 1) Design-wise, all companies are expected to have achromatic variations of their logos, as they make for simpler applications with high contrasts. These may very well be uploaded as the companies' main logos to Wikimedia.
> 2) The trend of low-differentiation, generic, over-flattened logos. Though this "minimalistic" trend is not at its peak anymore (with some companies reverting to more lively logos or rebranding again), there are still many corporations that have a "minimalistic" achromatic logo as their main application.
>
> Since it's unclear which is which, the removal of all achromatic colors is a limitation (in the sense that some logos are actually achromatic and lost), but makes for a better analysis of color.
> It is something I'd be interested in trying to solve again in the future, though.

## 20/12/2026

## Step D-06: Analysis and Building the Tool (finally)!

First, I want to know the overall color frequency!! For this, I'll focus on the main color! To get the main color of each, I can use the same idea I used before (min() with key=.get to find the smallest distance), but with max(), to keep the color term with the largest percentage:

```
# Getting each Logo's main color for analysis:

colors_2 = companies_for_analysis["colors_names"]

main_colors = []

for row in colors_2:

    
    main_color_of_logo = max(row, key=row.get)

    main_colors.append(main_color_of_logo)

companies_for_analysis["main_color"] = main_colors

companies_for_analysis["main_color"].head()
```
**Response:**
```
0       red
1      blue
2      blue
3      blue
4    yellow
Name: main_color, dtype: str
```

Nice!! It works!! Now, to calculate the percentage, apparently I can use value_counts, with normalize = True, as seen here (https://stackoverflow.com/questions/50558458/get-frequency-of-item-occurrences-in-a-column-as-percentage?__cf_chl_tk=CmYDLAiwq1jipY4fTdO9PUCdxM7kOqRFanPTns9Vwo8NgMGyvrdiymgvWUfFacLBfeuTqbau0_JXVaNtDyxYuRswbDpBy9MadEzesECFe_emkjQ6X5A-j-DO2_GFQJKgaWgpQr2tweNR7N_HHr4hyH8yV6T-F7wqXf-3); trying on my own dataframe:

```
companies_for_analysis["main_color"].value_counts(normalize=True) * 100
```
**Response**:
```
main_color
blue      32.665779
red       24.367510
brown     10.119840
orange     9.896138
green      8.479361
purple     8.250333
yellow     5.102530
pink       1.118509
```
Now to plot it, I followed the structure found here (https://stackoverflow.com/questions/49059956/pandas-plot-value-counts-barplot-in-descending-manner), and the logic to give the axes names found here (https://stackoverflow.com/questions/21487329/add-x-and-y-labels-to-a-pandas-plot): 

```
color_percentages_to_plot = companies_for_analysis["main_color"].value_counts(normalize=True) * 100

graph1 = color_percentages_to_plot.plot(kind = "barh")
graph1.set_xlabel("Percentage of Logos")
graph1.set_ylabel("Main Color")
```

As expected, blue and red are the most common colors, but I wasn't expecting them to make up over half of all the logos. There's a strong trend of green and pink logos in the last couple of years, but I guess this proportion can be explained by a sort of "relevance filter", where a company needs to be big enough to be in Wikidata, and as such, more traditional companies are what is being analysed.

Brown making up 10% of the logos is probably inflated, due to some darker warm colors being mathematically closer to the RGB value of brown. This is something I'd like to explore in a version 2.0.

I work as a Logo designer, which is why I chose this topic.
I had already planned to use the data from this project (and more advanced versions of the project itself) for my work, to help me map trends, competitions, market saturation or gaps. This provides a lot of strategic value for a brand, allowing it to attach itself to specific color-associations in its industry, or to explore a color gap, to have high differentiation in its sector. It's something I did manually (and on a much smaller scale) many times as a Junior Strategist and Innovation Specialist at CBA B+G (one of the biggest branding agencies in LATAM). It took a lot of time and effort, but always provided relevant information and direction.
In these manual analyses, we'd also not count achromatic values, for the same reasons cited here, so the reasoning (though convenient for my coding skills) has real world significance.

Comparing against the baseline is also an important choice, as it gives comparative data with the whole. It's not just about what's common or rare, but what is unusually common or rare.

This whole thing, taken further, can make for an extremely powerful tool for a small branding agency aiming to provide maximum value and insight for its clients (and makes for a great case on a website!).

Now to build the tool that allows me to check for color presence in a country or industry (or both!); 
I want something that takes user input, where the user can choose an industry and/or country by selecting one of the industryLabels and/or countryLabels of the sheet. It's not an open ended field, they must select from what exists in the sheet. Then, it compares to the baseline (the percentages identified above), saying how above or below average that concentration of color is for the specific variables chosen. (so, hypothetically, if the user chose Cars and Germany, and 65.2% of the logos were blue, the comparison would say something like "2x", as it's two times the baseline blue value (32.66)). 

> **Update on 20/12/2026, after finishing the project:**  
> The dropdown idea was dropped, as I have no idea how it interacts with PDFs, GitHub, the evaluator's computer, and also no idea how to do it. Felt beyond the scope of the assignment and risky. Just filling in the function call is less elegant but guaranteed to work and within my capabilities.

References/Readings I used for this part: (https://stackoverflow.com/questions/41822226/how-to-create-interactive-charts), (https://stackoverflow.com/questions/41667397/interactive-boxplot-with-pandas-and-jupyter-notebook/41667906#41667906), (https://stackoverflow.com/questions/17071871/how-do-i-select-rows-from-a-dataframe-based-on-column-values)

made some decent progress I think:

```
all_industries = (companies_for_analysis["industryLabel"].value_counts().index)

all_countries = (companies_for_analysis["countryLabel"].value_counts().index)

all_industries_list = list(all_industries)
all_countries_list = list(all_countries)

all_industries_list = (["all"] + all_industries_list)
all_countries_list = (["all"] + all_countries_list)


selection = companies_for_analysis
selection_industry = []
selection_country = []
selection_filtered = []

if selection_industry is not "all":
    selection_filtered = selection.loc[selection["industryLabel"] == selection_industry]

if selection_country is not "all":
    selection_filtered  = selection.loc[selection["countryLabel"] == selection_country]
    



user_selection_plot = selection_filtered["main_color"].value_counts(normalize=True) * 100

graph2 = user_selection_plot.plot(kind = "barh")
graph2.set_xlabel("Percentage of Logos")
graph2.set_ylabel("Main Color")
```

Still is not functional, I need to find a way to make it respond to user inputs. I've found this INCREDIBLE tutorial (https://nipunbatra.github.io/psdv-teaching/notebooks/widgets.html), which has a problem similar to mine, I'll follow its structure. I also complemented it with this (https://www.geeksforgeeks.org/python/how-to-plot-multiple-series-from-a-pandas-dataframe/) for plotting multiple things at once. This is what I ended up with:

```
# trying to make the interactive tool 

all_industries = (companies_for_analysis["industryLabel"].value_counts().index)

all_countries = (companies_for_analysis["countryLabel"].value_counts().index)

all_industries_list = list(all_industries)
all_countries_list = list(all_countries)

all_industries_list = (["all"] + all_industries_list)
all_countries_list = (["all"] + all_countries_list)


selection = companies_for_analysis

def show_colors(industry = "all", country = "all"):

    filtered = selection if industry == "all" else selection.query("industryLabel == @industry")
    out = filtered if country == "all" else filtered.query("countryLabel == @country")

    size = len(out)
    if size == 0: 
        return "No logos match these filters, please try another combination."
    elif size < 100:
        print("Fewer than 100 companies: treat these results as indicative only.")

    print(str(size) + " logos found with these filters.")
            
 
    user_selection_plot = out["main_color"].value_counts(normalize=True) * 100
    baseline_plot = companies_for_analysis["main_color"].value_counts(normalize=True) * 100
    ratio = user_selection_plot / baseline_plot

    print(ratio.fillna(0).sort_values(ascending=False).round(2))

    to_plot = pd.DataFrame ({"This selection" : user_selection_plot, "All logos" : baseline_plot})
    to_plot = to_plot.fillna(0)


    graph2 = to_plot.plot(kind = "barh")
    graph2.set_xlabel("Percentage of Logos")
    graph2.set_ylabel("Main Color")

    return graph2
```

Tested it a couple of times, and it worked great!! In my most ambitious project idea, and as a designer, I wanted this to have better a UI, and give the user a dropdown menu to choose from the countryLabels and industryLabels, instead of copying and pasting, but I do believe that what I have so far accomplishes my original project idea, and works as a tool to consult the colors of logos in given countries and/or industries. I am very satisfied with it for a first coding project, and feel like I learned an incredible amount. If I had known how complex this would be without any prior python experience, I might have chosen a simpler idea, but I am proud that I saw this through.

### Testing the tool

**First test: all**  
`show_colors()`

![Test 1: all logos](report_imgs/tool_test1_all.png)

Sanity check, just to see if it's all working properly. It was.

**Second test: Brazil, all industries**  
`show_colors("all", "Brazil")`

![Test 2: Brazil](report_imgs/tool_test2_brazil.png)

Really interesting finding on the first real test! Brazil has a higher frequency of blue and green as the main color of their logos. With all other colors being equally or less frequent. These are the colors of the Brazilian flag, so it makes sense more companies would use them. Of course this doesn't prove causality, but it's an interesting finding. (Yellow is also one of the flag's colors, and though there are more logos using it than the baseline, the ratio is only 1.02x, not relevant enough. I'd be interested in seeing how a larger data set affects these numbers).

**Third test: Fast food, United States**  
`show_colors("fast food", "United States")`

![Test 3: fast food, United States](report_imgs/tool_test3_fastfood_us.png)

With only 20 brands, this offers no proof whatsoever, but it does signal towards the stereotypical idea of fast food being red and yellow, as these colors make you hungry. Again, no causality proven.
