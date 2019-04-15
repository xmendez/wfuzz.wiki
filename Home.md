Wfuzz has been created to facilitate the task in web applications assessments and it is based on a simple concept: it replaces any reference to the FUZZ keyword by the value of a given payload.

**A payload in Wfuzz is a source of data.**

This simple concept allows any input to be injected in any field of an HTTP request, allowing to perform complex web security attacks in different web application components such as: parameters, authentication, forms, directories/files, headers, etc.

### Wfuzz is more than a web content scanner:

Wfuzz could help you to secure your web applications by finding and exploiting web application vulnerabilities. Wfuzz’s web application [vulnerability scanner](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=2ahUKEwjPj6nJuNHhAhXGeisKHf-LBtEQFjAAegQIAhAB&url=https%3A%2F%2Fsecure.wphackedhelp.com%2F&usg=AOvVaw0QH7xeNl6stevOupq8nEx_) is supported by plugins.

Wfuzz is a completely modular framework and makes it easy for even the newest of Python developers to contribute. Building plugins is simple and takes little more than a few minutes.

Wfuzz exposes a simple language interface to the previous HTTP requests/responses performed using Wfuzz or other tools, such as Burp. This allows you to perform manual and semi-automatic tests with full context and understanding of your actions, without relying on a web application scanner underlying implementation.


### User-guide 

### Installation

* [pip-install-wfuzz](https://wfuzz.readthedocs.io/en/latest/user/installation.html#pip-install-wfuzz)
* [Get the Source Code](https://wfuzz.readthedocs.io/en/latest/user/installation.html#get-the-source-code)
* [Dependencies](https://wfuzz.readthedocs.io/en/latest/user/installation.html#dependencies)

### Installation issues 

* [Pycurl on MacOS](https://wfuzz.readthedocs.io/en/latest/user/installation.html#pycurl-on-macos)
* [Pycurl on Windows](  https://wfuzz.readthedocs.io/en/latest/user/installation.html#pycurl-on-windows)
* [PyCurl SSL bug](https://wfuzz.readthedocs.io/en/latest/user/installation.html#pycurl-ssl-bug)

### Getting Started 

* [Getting help](https://wfuzz.readthedocs.io/en/latest/user/getting.html#getting-help)
* [Payloads](https://wfuzz.readthedocs.io/en/latest/user/getting.html#payloads)
* [Filters]( https://wfuzz.readthedocs.io/en/latest/user/getting.html#filters)

### Basic Usage 

* [Fuzzing Paths and Files](https://wfuzz.readthedocs.io/en/latest/user/basicusage.html#fuzzing-paths-and-files)
* [Fuzzing Parameters In URLs]( https://wfuzz.readthedocs.io/en/latest/user/basicusage.html#fuzzing-parameters-in-urls)
* [Fuzzing POST Requests](https://wfuzz.readthedocs.io/en/latest/user/basicusage.html#fuzzing-post-requests)
* [Fuzzing Cookies](https://wfuzz.readthedocs.io/en/latest/user/basicusage.html#fuzzing-cookies)
* [Fuzzing Custom headers](https://wfuzz.readthedocs.io/en/latest/user/basicusage.html#fuzzing-custom-headers)
* [Fuzzing HTTP Verbs](https://wfuzz.readthedocs.io/en/latest/user/basicusage.html#fuzzing-http-verbs)
* [proxies](https://wfuzz.readthedocs.io/en/latest/user/basicusage.html#proxies)
* [Authentication]( https://wfuzz.readthedocs.io/en/latest/user/basicusage.html#authentication)
* [Recursion](https://wfuzz.readthedocs.io/en/latest/user/basicusage.html#recursion)
* [Performance](https://wfuzz.readthedocs.io/en/latest/user/basicusage.html#perfomance)
* [Writing to a file](https://wfuzz.readthedocs.io/en/latest/user/basicusage.html#writing-to-a-file)
* [Different output](https://wfuzz.readthedocs.io/en/latest/user/basicusage.html#different-output)

### Advanced Usage

* [Wfuzz global options]( https://wfuzz.readthedocs.io/en/latest/user/advanced.html#wfuzz-global-options)
* [Iterators: Combining payloads](https://wfuzz.readthedocs.io/en/latest/user/advanced.html#iterators-combining-payloads)
* [Encoders](https://wfuzz.readthedocs.io/en/latest/user/advanced.html#encoders)
* [Scan/Parse Plugins](https://wfuzz.readthedocs.io/en/latest/user/advanced.html#scan-parse-plugins)
* [Recipes](https://wfuzz.readthedocs.io/en/latest/user/advanced.html#recipes)
* [Scan Mode: Ignore Errors and Exceptions](https://wfuzz.readthedocs.io/en/latest/user/advanced.html#scan-mode-ignore-errors-and-exceptions)
* [Filter Language](https://wfuzz.readthedocs.io/en/latest/user/advanced.html#filter-language)
* [Reutilising previous results](https://wfuzz.readthedocs.io/en/latest/user/advanced.html#reutilising-previous-results)

### Library Guide

* [Library Options](https://wfuzz.readthedocs.io/en/latest/library/guide.html)
* [Fuzzing a URL](https://wfuzz.readthedocs.io/en/latest/library/guide.html#fuzzing-a-url)
* [FuzzSession object](https://wfuzz.readthedocs.io/en/latest/library/guide.html#fuzzsession-object)
* [Get payload](  https://wfuzz.readthedocs.io/en/latest/library/guide.html#get-payload)
* [Get session](https://wfuzz.readthedocs.io/en/latest/library/guide.html#get-session)

Documentation is available at http://wfuzz.readthedocs.io

