Wfuzz can be used to look for hidden content, such as files and directories, within a web server, allowing to find another attack vectors. It is worth noting that, the success of this task depends highly on the dictionaries used.

However, due to the limited number of platforms, default installations, known resources such as logfiles, administrative directories, a considerable number of resources are located in predictable locations. Therefore, brute forcing these contents becomes a more feasible task.


Wfuzz contains some dictionaries, other larger and up to date open source word lists are:

* https://code.google.com/p/fuzzdb/
* https://github.com/danielmiessler/SecLists

Below is shown an example of wfuzz looking for common files:

```
$ python wfuzz.py -w wordlist/general/common.txt http://testphp.vulnweb.com/FUZZ                                                                                                                                                               
********************************************************
* Wfuzz 2.2 - The Web Bruteforcer                      *   
********************************************************

Target: http://testphp.vulnweb.com/FUZZ
Total requests: 950 

==================================================================
ID      Response   Lines      Word         Chars          Request    
==================================================================

00000:  C=404     13 L        84 W          570 Ch        "2000"
00001:  C=404     13 L        84 W          570 Ch        "02"
00002:  C=404     13 L        84 W          570 Ch        "01"
...
00947:  C=404     13 L        84 W          570 Ch        "all"
00948:  C=404     13 L        84 W          570 Ch        "e" 
00949:  C=404     13 L        84 W          570 Ch        "00"

Total time: 5.181488
Processed Requests: 950 
Filtered Requests: 0
Requests/sec.: 183.3450
```

On the previous command, the -w switch is used to specify the payload, in this case a simple file with words (a dictionary), and the URL contains the word FUZZ at the end of the path fragment, therefore we are looking for new web server directories.

Payloads are normally specified with the -z parameter but the -w switch, is a convinient alias for -z file,wordlist/general/common.txt.

