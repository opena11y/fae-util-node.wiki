# Notes for Impleemntation

## Results files

### status.txt 

status=processing | complete
url=[last URL processed]
processed=117
unprocessed=2
excluded=237
filtered=87
time=508.031


### Excluded URLs

Only the files that were excluded by configuration (e.g. pdf, docx, jpeg).

* excluded_urls.csv (each link contains "[url excluded]","[url excluded resource found]", "[file extension]"
* excluded_urls.txt (simple list of excluded URLs)

### Processed URLs

* processed_urls.csv (each link contains "[url processed]","[url actual returned]","[url where resource found]", [status code], [processing time]
* processed_urls.txt (simple list of processed URLs)


### filtered URLs

* filtered_urls.csv (each link contains "[url filtered]","[url where filtered page found]"
* filtered_urls.txt (simple list of filtered URLs)

### Unprocessed URLs 

Pages that should be part of report, but evaluation failed for some reason.

* unprocessed_urls.csv (each link contains "[url processed]","[url actual returned]","[url where resource found]", [status code], [processing time]
* unprocessed_urls.txt (simple list of processed URLs)

### 

## Example Configurations

### Example 1

The following will start at `url=http://www.umt.edu/sell` and only include urls that start with that domain and path and will create a director named `umt_sell` to output results.  If directory exits it will exit with a message saying "directory X already exits".


```
url=http://www.umt.edu
path=sell
outputDirectory=umt_sell
scripts=openajax_a11y/scripts.txt
maxPages=300
depth=3
wait=90000
```
### Example 2

Starts at `url=http://msn.com`

Include urls that start with:
* http(s)://msn.com
* http(s)://*.msn.com (except onmobile.msn.com)
* http(s)://bing.com
* http(s)://foxsports.com

```
url=http://msn.com/
spanDomains=msn.com,bing.com,foxsports.com
excludeDomains=onmobile.msn.com
outputDirectory=msn_firefox_bing_2
scripts=openajax_a11y/scripts.txt
browserVersion=firefox
depth=3
```
### Example 3

Starts at `http://www.shaverscreek.org/`

Include urls that start with:
* http(s)://www.shaverscreek.org
* http(s)://shaverscreek.org
* http(s)://*.shaverscreek.org


```
url=http://www.shaverscreek.org/
spanDomains=shaverscreek.org
outputDirectory=shaverscreek
scripts=openajax_a11y/scripts.txt
browserVersion=firefox
depth=3
```