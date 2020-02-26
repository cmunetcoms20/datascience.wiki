This page will aim to clearly layout and document the Django API provided by default by launching the application.  
 
```
GET /asn          // Returns the details about a particular ASN or list of ASN's.
```
```json
{
	"asn": ["123166", "434091", "392373"]
}

returns

{
    "asns": [
        {
            "asn": "123166",
            "risk": "0"
        },
        {
            "asn": "434091",
            "risk": "0"
        },
        {
            "asn": "392373",
            "risk": "0"
        }
    ]
}
```



```
GET /ip            // Returns the details about a particular IP or list of IP's.
```
```json
{
	"ip":["128.237.129.154"]
}

returns

{
    "asns": [
        {
            "17054": 76.83333333333336
        }
    ]
}
