
```
site:megacorpone.com
```

```
site:megacorpone.com filetype:txt or ext:php,xml,py
```

### To find non html page

#### - for non results
```
site:megacorpone.com -filetype:html
```

#### find pages that contain "index of" in the title and the words "parent directory" on the page
```
 intitle:"index of" "parent directory"
```

...
Basic Information Gathering

	1.	site:megacorpone.com
	2.	site:megacorpone.com -www
(To identify subdomains.)

Directory and File Discovery

	3.	site:megacorpone.com intitle:"index of"
	4.	site:megacorpone.com ext:php | ext:html | ext:asp | ext:jsp
	5.	site:megacorpone.com filetype:pdf | filetype:doc | filetype:docx | filetype:xls | filetype:xlsx

Vulnerable Pages or Parameters

	6.	site:megacorpone.com inurl:"admin"
	7.	site:megacorpone.com inurl:"login"
	8.	site:megacorpone.com inurl:"signup"
	9.	site:megacorpone.com inurl:"register"
	10.	site:megacorpone.com inurl:"forgot password"
	11.	site:megacorpone.com inurl:"upload"

Configuration Files and Sensitive Data

	12.	site:megacorpone.com ext:env | ext:yaml | ext:json | ext:xml
	13.	site:megacorpone.com ext:conf | ext:ini | ext:log
	14.	site:megacorpone.com "password" filetype:txt | filetype:csv

Leaked Information

	15.	site:megacorpone.com "username" "password"
	16.	site:megacorpone.com "confidential"
	17.	site:megacorpone.com "private"

Source Code and Repositories

	18.	site:megacorpone.com ext:sql | ext:db
	19.	site:megacorpone.com "gitlab" | "github" | "bitbucket"
	20.	site:megacorpone.com "source code"

Bonus Tips

	•	Combine dorks with cache: for cached versions of pages.
	•	Use related:megacorpone.com to discover similar sites, potentially for third-party apps or vendors.
	•	Include the site: dork with -ext:pdf to filter out irrelevant documents.
...


## Exploit Dorking
```
kali@kali:~$ firefox --search "Microsoft Edge site:exploit-db.com"
```

> Listing 4 - Using Google to search for Microsoft Edge exploits on exploit-db.com

