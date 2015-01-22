### Intro

Filtering results in Wfuzz is a key aspect:

* Big dictionaries could generate a great amount of output and can easily drown out legitimate valid results. 
* Triaging HTTP responses is key to perform some attacks, for example, in order to check for the presence of a SQL injection vulnerability we need to distinguish a legitimate response from the one that generates an error or different data.

Wfuzz allows to filter by HTTP response codes and the length of the received information (in the form of words, characters or lines). Regular expressions can be used also. Two approaches can be taken: showing or hiding results matching a given filter.

### Hiding responses

The following command line parameters can be used to hide certain HTTP responses "--hc, --hl, --hw, --hh". For example, the following command filters the web resources unknown by the web server (http://en.wikipedia.org/wiki/HTTP_404):

```
python wfuzz.py -w wordlist/general/common.txt --hc 404 http://testphp.vulnweb.com/FUZZ    
```

Multiple values can be specified, for example, the following wfuzz execution adds the forbidden resources to the filter:

```
python wfuzz.py -w wordlist/general/common.txt --hc 404,403 http://testphp.vulnweb.com/FUZZ    
```

#### Soft 404

Lines, words or chars are handy when we are looking for resources with the same return status code. For example, it is a common behaviour (sometimes due to misconfiguration) that web servers return a custom error page with a 200 response code, this is known as soft 404.

Below is shown an example:

```
$ python wfuzz.py -w wordlist/general/common.txt --hc 404 http://datalayer.io/FUZZ  
********************************************************
* Wfuzz 2.2 - The Web Bruteforcer                      *
********************************************************

Target: http://datalayer.io/FUZZ
Total requests: 950

==================================================================
ID      Response   Lines      Word         Chars          Request    
==================================================================

00000:  C=200    279 L       635 W         8972 Ch        "W3SVC3"
00001:  C=200    279 L       635 W         8972 Ch        "Log"
00002:  C=200    279 L       635 W         8972 Ch        "10"
00003:  C=200    279 L       635 W         8972 Ch        "02"
00004:  C=200    279 L       635 W         8972 Ch        "2005"
...
00024:  C=200    301 L       776 W         9042 Ch        "about"
...
```

Looking carefully at the latter results, is easy to ascertain that all the "not found" resources have a common patter of 279 lines, 635 words and 8972 chars. Thus, we can improve our previous filter by using this information (various filters can be combined):

```
$ python wfuzz.py -w wordlist/general/common.txt --hc 404 --hh 8972  http://datalayer.io/FUZZ  
********************************************************
* Wfuzz 2.2 - The Web Bruteforcer                      *
********************************************************

Target: http://datalayer.io/FUZZ
Total requests: 950

==================================================================
ID      Response   Lines      Word         Chars          Request    
==================================================================

00022:  C=200    301 L       776 W         9042 Ch        "about"
00084:  C=302      0 L         0 W            0 Ch        "blog"
00192:  C=302      0 L         0 W            0 Ch        "css"
00244:  C=302      0 L         0 W            0 Ch        "doc"
00287:  C=200    251 L       925 W        10306 Ch        "example"
00360:  C=200    234 L       392 W         6159 Ch        "help"
00381:  C=302      0 L         0 W            0 Ch        "images"
00383:  C=302      0 L         0 W            0 Ch        "img"
00391:  C=200    420 L      1230 W        14566 Ch        "index"
00418:  C=302      0 L         0 W            0 Ch        "js"
00588:  C=302      0 L         0 W            0 Ch        "press"
00696:  C=200    456 L      1295 W        15119 Ch        "service"
00751:  C=200    238 L       512 W         6191 Ch        "store"
00788:  C=302      0 L         0 W            0 Ch        "text"
00913:  C=302      0 L         0 W            0 Ch        "template"

Total time: 13.92619
Processed Requests: 950
Filtered Requests: 935
Requests/sec.: 68.21676
```

### Showing responses

Showing results works the same way as hiding results but using the command line parameters preceded by an "s": "--sc, --sl, --sw, --sh".

### Regex filters

The command line parameters "--ss" and "--hs" allow to filter the responses using a regular expression against the returned content. For example, the following allows to find web servers vulnerables to "shellshock" (see http://edge-security.blogspot.co.uk/2014/10/scan-for-shellshock-with-wfuzz.html for more information):

```
$ wfuzz.py -H "User-Agent: () { :;}; echo; echo vulnerable" --ss vulnerable -w cgis.txt http://localhost:8000/FUZZ     
```

A valid python regex should be used within these switches or an error will be prompted:

```
$ python wfuzz.py -w wordlist/general/common.txt --hs "error)"  http://datalayer.io/FUZZ  

Fatal exception: Invalid regex expression: unbalanced parenthesis
```

### Using the baseline

Filters can be build against an HTTP response reference, called the "baseline". For example, the previous command for filtering "not found" resources using the --hh switch could have be done by using the following command:

```
$ python wfuzz.py -w wordlist/general/common.txt --hh BBB  http://datalayer.io/FUZZ{notthere}
...
00000:  C=200    279 L       635 W         8972 Ch        "notthere"
00001:  C=200    301 L       776 W         9042 Ch        "about"
00004:  C=200    456 L      1295 W        15119 Ch        "service"
...
```

Here the {} marks the value of the FUZZ word for this first HTTP request, and then the response can be used specifying "BBB" as a filter value. 

It is also a good practice to filter using the baseline instead of only by the 404 status code, as interesting information can be missed. For example, a website formed by several web servers may return different HTTP 404 responses for each of the different web servers and the baseline may help to  not miss this. For example:





