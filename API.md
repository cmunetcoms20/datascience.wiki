This page will aim to clearly layout and document the Django API provided by default by launching the application.  
 
```
GET /asn              // Returns the details about a particular ASN or list of ASN's.

{
	"asn": ["123166", "434091", "392373"]
}
```
## Returns

```json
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


# Get all of the details about a particular IP.
```
GET /ip
```

