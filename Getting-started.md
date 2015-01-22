Wfuzz is a web application brute forcer. A brute force attack is a method to determine an unknown value by using an automated process to try a large number of possible values.

Wfuzz was created to facilitate the task in web applications assessments and it is based on a simple concept: it replaces any reference to the keyword FUZZ by the value of a given payload. A payload in Wfuzz is a source of input data.

This simple concept allows any input to be injected in any field of an HTTP request, allowing to perform complex brute force attacks in different web application components such as: parameters, authentication, forms, directories/files, headers, etc.

You can use Wfuzz to find several type of vulnerabilities:

* Predictable credentials
* Predictable sessions identifier (session idʼs)
* Predictable resource location (directories and files)
* Injections
* Path traversals
* Overflows
* Cross site scripting
* Authentication flaws
* Insecure direct object references
* Etc.

Wfuzz output allows to analyze the web server responses and filter the desired results based on the HTTP response message obtained, for example, response codes, response length, etc.

A typical Wfuzz command line execution, specifying a dictionary payload and a URL, looks like this:

```
$ python wfuzz.py -w wordlist/general/common.txt http://testphp.vulnweb.com/FUZZ
```
The obtained output is shown below:

```
********************************************************
* Wfuzz 2.2 - The Web Bruteforcer                      *
********************************************************

Target: http://testphp.vulnweb.com/FUZZ
Total requests: 950

==================================================================
ID      Response   Lines      Word         Chars          Request    
==================================================================

00006:  C=301      7 L        12 W          184 Ch        "admin"
00135:  C=403     10 L        29 W          263 Ch        "cgi-bin"
00379:  C=301      7 L        12 W          184 Ch        "images"
00686:  C=301      7 L        12 W          184 Ch        "secured"
...
00935:  C=301      7 L        12 W          184 Ch        "CVS"

Total time: 4.214460
Processed Requests: 950
Filtered Requests: 0
Requests/sec.: 225.4143
```

Each line provides the following information:

- ID: The request number in the order that it was performed.
- Response: Shows the HTTP response code.
- Lines: Shows the number of lines in the HTTP response.
- Word: Shows the number of words in the HTTP response.
- Chars: Shows the number of characters in the HTTP response.
- Request: Shows the payload used.
