# Signing_API_Requests

## Safety certificate

For the current apikey application and modification, please perform related operations on the API Management page. ApiKey is the API access key, and PrivateKey is the key for the user to sign the request (visible only when applying).

**Important: These two keys are closely related to account security and should not be disclosed to others at any time.**

## Legal request structure
For security reasons, API requests other than the Quotes API must be signed. A legal request consists of two parameters: business parameters and public parameters.

### Public request parameter

* Encoding format (charset): The encoding format requested, such as utf-8, gbk, gb2312, etc.
* Content encryption key (encrypt_key): aes key, random value
* API key (api_key) : User API key
* Data format (format) : JSON only supported
* Version: The version of the interface being called, fixed at: 1.0
* Signature type (sign_type) : signature type, default RSA256 signature
* Timestamp (timestamp) : The time the request was sent, accurate to the millisecond
* Business parameter (content): After the business parameter is converted to json, aes is encrypted.
* Signature (sign): The value calculated by the signature to ensure that the signature is valid and has not been tampered with, and the sign does not participate in the signature.

### Business parameter
* Business parameter (content): The service request parameter, the maximum length is not limited, all the request parameters except the public parameters must be placed in this parameter and passed through AES encryption.

## Signature operation and business parameter encryption
1. Business parameter encryption. Let's take the order request as an example.

	1 ) Get the json string of the business parameter
	
		String content = 
		{
			"api_key": "c821db84-6fbd-11e4-a9e3-c86000d26d7c",
			"symbol": "biex_eth",
			"type": "buy",
			"price": "680",
			"amount": "1.0"
		}
	2 ) Get the encrypted character string and add it to the request parameter
	
	Content encryption uses AES encryption, which needs to be added to the public parameters after encryption.
		
		    String encrypt = "123456789";
		    String encryptContent = "GErJ7UkNuYyLLUfrtcUI8acYb+C3VBC0e1Eo8rNtNIq0KskWz2bbh3x2U8K7R06bl6ckrd+unm0Ku/LpcCbdByAyrOhxDJx07WwX8TGZvlbQCWYa3Rhh2Fe+yB8QEG0rOplMvhxocAz8NEcfLFHfHjHULsbJqnPn2tl3u5fL79Co9PRSEg/m9SiWcF2KwQJ3XLNypvQ1wfPN/CFitdSAsZ8HfVXtxGOL6DxEfN+nevsEhRawW6+Jfzs0iDQmJi/llSJzEP8LWZm7h6fBitF+zFrN3s5aLFaXQl7vUxKlNvQZTQyySNvTOhlK5oT4SlU/yXmFBDOlL6GNuNXf7Emv5g==";
		
2. Generate signature

	1 ) Get request parameter json
	
		String json = 
		{
			"charset": "utf-8",
			"encrypt_key": "123456789",
			"api_key": "8z4N6PF7qPD2VisGCgr5CkNzsWpzZRAevgfdTWLmXIeqVtRmfy1wWY4EcblG2hEF",
			"format": "JSON",
			"version": "1.0",
			"sign_type": "RSA2",
			"timestamp": "1533718828",
			"content": "GErJ7UkNuYyLLUfrtcUI8acYb+C3VBC0e1Eo8rNtNIq0KskWz2bbh3x2U8K7R06bl6ckrd+unm0Ku/LpcCbdByAyrOhxDJx07WwX8TGZvlbQCWYa3Rhh2Fe+yB8QEG0rOplMvhxocAz8NEcfLFHfHjHULsbJqnPn2tl3u5fL79Co9PRSEg/m9SiWcF2KwQJ3XLNypvQ1wfPN/CFitdSAsZ8HfVXtxGOL6DxEfN+nevsEhRawW6+Jfzs0iDQmJi/llSJzEP8LWZm7h6fBitF+zFrN3s5aLFaXQl7vUxKlNvQZTQyySNvTOhlK5oT4SlU/yXmFBDOlL6GNuNXf7Emv5g=="
		}
		
	2 ) Get the tag string
	
	The parameter names are sorted in ASCII order (UTF-8 encoding, and URI encoding, hexadecimal characters must be capitalized, such as ':' will be encoded as '%3A', spaces are encoded as '% 20'). For example, the following is the original order of the request parameters, after encoding.
		
		https://api.bitms.com/api/v1/order/order?
		charset=utf-8
		&encrypt_key=123456789
		&api_key=8z4N6PF7qPD2VisGCgr5CkNzsWpzZRAevgfdTWLmXIeqVtRmfy1wWY4EcblG2hEF
		&format=JSON
		&version=1.0
		&sign_type=RSA2
		&timestamp=1533718828
		&content=GErJ7UkNuYyLLUfrtcUI8acYb+C3VBC0e1Eo8rNtNIq0KskWz2bbh3x2U8K7R06bl6ckrd+unm0Ku/LpcCbdByAyrOhxDJx07WwX8TGZvlbQCWYa3Rhh2Fe+yB8QEG0rOplMvhxocAz8NEcfLFHfHjHULsbJqnPn2tl3u5fL79Co9PRSEg/m9SiWcF2KwQJ3XLNypvQ1wfPN/CFitdSAsZ8HfVXtxGOL6DxEfN+nevsEhRawW6+Jfzs0iDQmJi/llSJzEP8LWZm7h6fBitF+zFrN3s5aLFaXQl7vUxKlNvQZTQyySNvTOhlK5oT4SlU/yXmFBDOlL6GNuNXf7Emv5g==
	    
	3 ) RSA256 signature
	
	Signing key(PrivateKey)
	
		MIIEvgIBADANBgkqhkiG9w0BAQEFAASCBKgwggSkAgEAAoIBAQDG+2iFh3W8nhrqzuKqSULmSCRtzo9hePnJ0HTuRvwdNxCrQFqKVoQinFO+nMchuKwJaDrz3jpvxxSsQiauw/t8NVfWFCFUh4iz7iuqiSG3rCYONIq3jcjgmc/gc7IJJdsq8DJw+Q74bm0H8PJ/7UE6Jz65hSOiOVAGWHIB7xKiFHHVwRzZwKFdhZsXv5u0aKQCtrOsVaeZ43i07HKPkTrqrZ0sqfayUefr5PitT1LM6jaBZxbw4kWc8CKDdv9prmQo5OUwc6MAE9EopydDJnRiYSIoPbx7je6opi9U5d319CN9y+CSAuucDNXdCE8ExgYKWeb9eScPO7b2fDDXftanAgMBAAECggEAZCtsEsx+mNV+93Xu5Yq8AvGOZTj3NTqRhOdL9igGAy8VVSCwc7PaERJhljOWi4NMF/BAvUPCZ0LxRUaH8rL2hzDTZxH7NXKFfw8HLHKcZrpi7gPFUWIvHeJQo82acsB79MG2oui+gJIWkUjay0vE6mGXUg2UQrZXctpTimWwG6cKfcSRjhwhAnYvp5yJaisRr9LAJnjDpt8QjKyFOg7QCohmL3afiqs6GqFvXfMwcuQhHcKHpCya4CEXIQtnBWhgaH9H0/2NERxjZaNEZVH9DRREQaGhR7ZAESKbetW9yJuMpWBsKpwV/ol+smUAy+9M3VteoWBxrft1EKa8/UYGAQKBgQD8ZueCurmpMJLrhJSc+Ac8y3ZL+XJIWVnHx7ThidzZVDHl6rZAHh3LV7Es8TKZUFRtDur5N/aygI40jIMawC0s9DqeDYwH4NbBClDpnYWSf3YjwfNPgFRY2Tuv+Ha6D1QfZRH/zbnVmlv5GyumCb48ZFM1OCQUefEombQfEyFc2QKBgQDJ0Y6+egxQlQ4bWvT7NSUZCkY9iji1qguetZ64sxzWlwndEBFkoQggAnu53J65MPEBzBgCG9X6zXQfm85WQRkhuIQpMMSWSl6sSP5DiiQ3T0q0PEgrG9F8bRFCTGi93H8TPGFYnH430UacOwFCjGktncStU53s+j+bbbLbmx+ffwKBgHjXh8XmQleHov/RlRlmAokP3I5ZWmbbKInmymolCDChB9bNPf6KrLcbP/+FZzVR6Wnhd4xkR9+EfxEXqPlYwwg/0gSz9bQb6JW5q619tmLCVbye8i/BACEduF7ytV01U5BIYoq3Y16qLZihco9nIMZnPhM/0r5e95/5nuw1y4ZZAoGBAI2zjHUi/oiJz4jXeVD0RKLrOtw0s5Kh3VzHCrWGVUY6cFt9z6iHBExtUe/y/qLqwR1Q7r50Su642MLkw6B+PqYVhv3g1vbrKsPu0FAdq0YGb15TQRy7gH/LmKWjPpuoOLUJ3RO5dUm9r8U8DKtsKOE1eAV2w1jDcGuyPzXAGhkDAoGBAPJm5qlO07jyVTO/EgqVcz7nSnhLmH0phkL47M0NABVf/t07ZykfAixMnmxVcK8e6pnVJuH2yNIWIYSyziQa5Zck/nz/Fmw1XFLB8hkk93KIda63EFq3z1ZtnQjebL/VPV9RzAlVt7PhPk/3hez6qeHPcyEJDabfQETVIkORoAvb
		
	Base64 encoding after obtaining the signature calculation result
	
		hNEVpJ+iaYiZjUK+9JCawllBac7TiUbLwwHMeY91JmotedKGhXtPggMhuumgJ13FrFbLefV2cPkMAY+IN8I9OEN7afaoe/xTWjhsqsuHixOYP0hYIwlCdJ8ARD6wHs6RlZ54I5GOZreqUXJtwQvsfgV2SN5yvUj5gGahYWMEZdSt10HAD1Pk+10AuFzDmLcOQtqaVUDQh2SADX1hm7yVM/AA/45M+8ekqiq/r7dUmktx1QvR2NzOs/yKMY9r94H/DfjsmhPWwCa3xbGHIRAjbq1WPAXE0QJKmRq0f0zC118194FK5X1fJUJ8fOo2U8Jqqqw/kRIiQRHWSlAvAcEWBaNgrcJ7flzcywEjX1Cgrv3CWHmASetFR17ThFWccPK0K6B2j0FV17hhkucI9fZRoTW5dtcaH04ItYBTDhwnIJAjvE8/Xqk5Q0KQ5JBDD9lk9z1DzNagGqHhbKoYp7ud+LV4nDZQMrdlXA6imsQuLqOZ8mmW81Lwt2NFKe/Q9yR08mJBtqLnR6zVJRIy/8pn1sqd8KbrVsWPu642zYOq2HgHnhtq3KrDM7WSLKWyENKJB0tzKLPA3YxBNSrEV3eCYDnLF8OHW/816/+6wRcKoJn+PmaBYoNnjocCfyF82ZdZu+ERywNkycJ1Vcl84YtUJKK8NfYLYDPZ0Ll6DIV3at1r/Ubx0w1nyZ5TA+F87P1Hgd3zb4zIqBhT+3+jV/3XDLrBWWOHe8hsTXbJY/f3lup37RjxjiqoUfzeNeQkVzyaMqhdExriuoRTkjXeQWP1g/qPIHsuoc2uPhN0NTbsD3cUIlvgdXtH+AtEubpaP8NIiGVWKJCVsZIgc24glbW49hclBlFJlyEhrwYEftFDBHCoxmsVPQ2FtPorOj2cBBwajbJidhOFxMePGAyPt4R/Vg8acDPxcKGMCvmvesXGv79AE8zkn9I6UOjrVSXbmvhtvg0uPwRyDiKNf1DmuUqmWLCaL8dFBW37crJmvZWfm/Y=
		
	Add the above value as the value of the parameter sign to the API request. When you add this parameter to a request, the value must be URI encoded.
    Ultimately, the API request sent to the server should be:
		
		https://api.bitms.com/api/v1/order/order?
		charset=utf-8
		&encrypt_key=123456789
		&api_key=8z4N6PF7qPD2VisGCgr5CkNzsWpzZRAevgfdTWLmXIeqVtRmfy1wWY4EcblG2hEF
		&format=JSON
		&version=1.0
		&sign_type=RSA2
		&timestamp=1533718828
		&content=GErJ7UkNuYyLLUfrtcUI8acYb+C3VBC0e1Eo8rNtNIq0KskWz2bbh3x2U8K7R06bl6ckrd+unm0Ku/LpcCbdByAyrOhxDJx07WwX8TGZvlbQCWYa3Rhh2Fe+yB8QEG0rOplMvhxocAz8NEcfLFHfHjHULsbJqnPn2tl3u5fL79Co9PRSEg/m9SiWcF2KwQJ3XLNypvQ1wfPN/CFitdSAsZ8HfVXtxGOL6DxEfN+nevsEhRawW6+Jfzs0iDQmJi/llSJzEP8LWZm7h6fBitF+zFrN3s5aLFaXQl7vUxKlNvQZTQyySNvTOhlK5oT4SlU/yXmFBDOlL6GNuNXf7Emv5g==
		&sign=hNEVpJ+iaYiZjUK+9JCawllBac7TiUbLwwHMeY91JmotedKGhXtPggMhuumgJ13FrFbLefV2cPkMAY+IN8I9OEN7afaoe/xTWjhsqsuHixOYP0hYIwlCdJ8ARD6wHs6RlZ54I5GOZreqUXJtwQvsfgV2SN5yvUj5gGahYWMEZdSt10HAD1Pk+10AuFzDmLcOQtqaVUDQh2SADX1hm7yVM/AA/45M+8ekqiq/r7dUmktx1QvR2NzOs/yKMY9r94H/DfjsmhPWwCa3xbGHIRAjbq1WPAXE0QJKmRq0f0zC118194FK5X1fJUJ8fOo2U8Jqqqw/kRIiQRHWSlAvAcEWBaNgrcJ7flzcywEjX1Cgrv3CWHmASetFR17ThFWccPK0K6B2j0FV17hhkucI9fZRoTW5dtcaH04ItYBTDhwnIJAjvE8/Xqk5Q0KQ5JBDD9lk9z1DzNagGqHhbKoYp7ud+LV4nDZQMrdlXA6imsQuLqOZ8mmW81Lwt2NFKe/Q9yR08mJBtqLnR6zVJRIy/8pn1sqd8KbrVsWPu642zYOq2HgHnhtq3KrDM7WSLKWyENKJB0tzKLPA3YxBNSrEV3eCYDnLF8OHW/816/+6wRcKoJn+PmaBYoNnjocCfyF82ZdZu+ERywNkycJ1Vcl84YtUJKK8NfYLYDPZ0Ll6DIV3at1r/Ubx0w1nyZ5TA+F87P1Hgd3zb4zIqBhT+3+jV/3XDLrBWWOHe8hsTXbJY/f3lup37RjxjiqoUfzeNeQkVzyaMqhdExriuoRTkjXeQWP1g/qPIHsuoc2uPhN0NTbsD3cUIlvgdXtH+AtEubpaP8NIiGVWKJCVsZIgc24glbW49hclBlFJlyEhrwYEftFDBHCoxmsVPQ2FtPorOj2cBBwajbJidhOFxMePGAyPt4R/Vg8acDPxcKGMCvmvesXGv79AE8zkn9I6UOjrVSXbmvhtvg0uPwRyDiKNf1DmuUqmWLCaL8dFBW37crJmvZWfm/Y=
		
