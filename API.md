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

To run the exact commands from the demo, in a variety of ways:
```

# Bash
```bash
curl --location --request GET 'http://ec2-54-80-241-7.compute-1.amazonaws.com:8000/asn' \
--header 'Content-Type: application/json' \
--header 'Content-Type: text/plain' \
--data-raw '{"asn":["17054", "204519", "577"]}'
```

# Python
```python
import requests

url = "http://ec2-54-80-241-7.compute-1.amazonaws.com:8000/asn"

payload = "{\n\t\"asn\":[\"17054\", \"204519\", \"577\"]\n}\n"
headers = {
  'Content-Type': 'application/json',
  'Content-Type': 'text/plain'
}

response = requests.request("GET", url, headers=headers, data = payload)

print(response.text.encode('utf8'))
```
# Powershell
```powershell
$headers = New-Object "System.Collections.Generic.Dictionary[[String],[String]]"
$headers.Add("Content-Type", "application/json")
$headers.Add("Content-Type", "text/plain")

$body = "{`n	`"asn`":[`"17054`", `"204519`", `"577`"]`n}`n"

$response = Invoke-RestMethod 'http://ec2-54-80-241-7.compute-1.amazonaws.com:8000/asn' -Method 'GET' -Headers $headers -Body $body
$response | ConvertTo-Json
```