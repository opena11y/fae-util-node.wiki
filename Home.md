# Example Configurations

## Example 1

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
## Example 2

```
url=http://www.msn.com/
spanDomains=bing.com,foxsports.com,com
excludeDomains=onmobile.msn.com
outputDirectory=msn_firefox_bing_2
scripts=openajax_a11y/scripts.txt
browserVersion=firefox
depth=3

```