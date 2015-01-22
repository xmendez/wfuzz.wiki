Several payloads can be used by specifying several -z or -w parameters and the corresponding FUZZ, ... , FUZnZ keyword where n is the payload number. The following example brute forces files, its extensions and the website directories at the same time:

```
$ python wfuzz.py  -z list,AJAX -z list,categories -w wordlist/general/extensions_common.txt --hc 404 http://testphp.vulnweb.com/FUZZ/FUZ2ZFUZ3Z  
...
00005:  C=200      0 L         9 W          195 Ch        "AJAX - categories - .php"
...
```



