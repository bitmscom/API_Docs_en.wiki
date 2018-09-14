## Safety certificate

For the current apikey application and modification, please perform related operations on the API Management page. ApiKey is the API access key, and SecretKey is the key for the user to sign the request (visible only when applying).

**Important: These two keys are closely related to account security and should not be disclosed to others at any time.**

## Legal request structure
For security reasons, API requests other than the Quotes API must be signed. A legal request consists of two parameters: business parameters and public parameters.

### Public request parameter

* Encoding format (charset): The encoding format requested, Only supported UTF-8.
* Content encryption key (encrypt_key): aes key, random value
* API key (api_key) : User API key
* Data format (format) : Only supported JSON, fixed as: json
* Version: The version of the interface being called, fixed as: 1.0
* Signature type (sign_type) : signature type, default RSA256 signature
* Timestamp (timestamp) : The time of sending request, accurate to milliseconds
* Business parameter (content): After the business parameter is converted to json, aes is encrypted.
* Signature (sign): The value calculated by the signature to ensure that the signature is valid and has not been tampered with, and the sign does not participate in the signature.

### Business parameter
* Business parameter (content): The business request parameter, the maximum length is not limited, all the request parameters except the public parameters must be placed in this parameter and passed through AES encryption.

## Signature operation and business parameter encryption

1. Business parameter encryption. Let's take the order request as an example.

	1 ) Get the json string of the business parameter

		contentJson = "{"symbol":"btc2usd","type":"limit","direct":"sell","amount":0.001,"price":5000}"

	2 ) Get the content parameter
	
    The business parameters are AES-128 encrypted and the content value is obtained.
    Note: For GET requests, the content parameter is placed on the request header just like the public parameter. For POST requests, the content parameter is placed in the body.

		AES encryption key: encrypt = "123456789";
		AES encryption type: encryptType = "AES";
		AES encryption mode is: CBC
		AES fill mode is: PKCS5Padding
		The AES initialization vector parameter is: iv = "0102030405060708";
		Content is encrypted: encryptContent = "czfWA+2oJG4MQIUh4brHDfsGbCFkGQjlDRaO6++BVY4XFaNEU8tt0LJmkTSrdz+MJdE2w8UZYxBDRQKFi0wq42phXT7wOOl3U4zDIrjgyZQ=";
		Encode the encrypted string: query=czfWA%2B2oJG4MQIUh4brHDfsGbCFkGQjlDRaO6%2B%2BBVY4XFaNEU8tt0LJmkTSrdz%2BMJdE2w8UZYxBDRQKFi0wq42phXT7wOOl3U4zDIrjgyZQ%3D
		Finally, serialize the string obtained above to get the content parameter : content: {99, 111, 110, 116, 101, 110, 116, 61 more}
		
2. Generate signature

	1 ) Get request parameter json
	
	Note: The content used for signing here is the value of `encryptContent` .
	
		String requestJson = 
		{
			"charset": "UTF-8",
			"encrypt_key": "123456789",
			"api_key": "8z4N6PF7qPD2VisGCgr5CkNzsWpzZRAevgfdTWLmXIeqVtRmfy1wWY4EcblG2hEF",
			"format": "JSON",
			"version": "1.0",
			"sign_type": "RSA2",
			"timestamp": "1533718828",
			"content": "czfWA+2oJG4MQIUh4brHDfsGbCFkGQjlDRaO6++BVY4XFaNEU8tt0LJmkTSrdz+MJdE2w8UZYxBDRQKFi0wq42phXT7wOOl3U4zDIrjgyZQ="
		}
		
	2 ) 	Get the waiting for signature string
	
	Sort the first letter of the Key in the key-value pair in ascending order, use the '=' stitching between the key-value pairs, and the multiple-key pairs using the '&' stitching
		
		signContent = "api_key=pFNxpvdQuq9Unv23bhtQVMqI9ybuh3pH9YXf28dRY5MoKP20L74ra3cxgZFrwG13
                      &charset=UTF-8
                      &content=czfWA+2oJG4MQIUh4brHDfsGbCFkGQjlDRaO6++BVY4XFaNEU8tt0LJmkTSrdz+MJdE2w8UZYxBDRQKFi0wq42phXT7wOOl3U4zDIrjgyZQ=
                      &encrypt_key=123456789
                      &format=json
                      &sign_type=RSA2
                      &timestamp=1534382890014
                      &version=1.0"
	    
	3 ) RSA256 signature
	
	Signature key (SecretKey)
	
		MIIEvgIBADANBgkqhkiG9w0BAQEFAASCBKgwggSkAgEAAoIBAQCJMYcuisA/5w1Mmzj25SQCqBEdVQwi/Px85lcKk4js0loMYvh24dR1W9HcD87tf4U172zj/eIZ2L5EZdsGpfNmOrg35Ru6ZCIKaOabKcusqgsMugSZoIKrbPlgdVlFTEvZmVTFEiDgCjYSUl2Jv52uH4L9hCGX3DoWce4Ab1BqEGgGK7WjDaBv+w3FYa2jncf29dTHGGrf+6f/rUpA2YCSKjy5VOYGlD2OuIFgw36f3BDWgwhqTOXNshFRZ2SUmeFXDFLWk3MdMasAqBlho8zwAdxBuBzCQQG8VqyBLhYg2VR6HxjM/8rb8xFY2dOLp8E0lZNYbFm2yghcUTAUSRj9AgMBAAECggEAOqq0TQHGbk0mkcC63lFkUcJ+9xUcSIX4joyNYhdu8R6OpUdZSrUNflYSatFTwpnKZCMLZH93xWe7DVKlE7W5XNj1V+mgLteM+viazHVWBHL+oKWXO/64ggfqqAXmc8zJjraT2mYDKusS7kjMeRA4pHITOMfc+aySJnD3vrXbJE9Uysvp3L2Dzu653XxsF40HMNRy/o3ld1IFZQjgJ91K8/3HNBRlYyJPJLEdqfSjYoaH24Mdhkm14D6ab6ReZmF/Gx5jVVofo4DSwzeZaSf7u3ohtQa8A0EWJptYYDg5aPdCGU3PeT2oLDJ0P2wcA64BihCt1X/FdKYVQy5S/Csd/QKBgQDuZGTDStJ/PWRg/vmH8fguM9JXrDTbtSf8wHoJ4Lwfs9LFzwyQHtc7aRbsS7TXkCFBFqr6AzhQsVQ3rb1XRYaOd5WWlR/zqqc+OJ6ZxhEixpTNCGCAotPJMTxK6H3NKaNdp7xsOyw3CJmGE4LaZeHZXi76DGxaxjUgc1LYphwOiwKBgQCTU6Hol4pG38lpL3i2We8zhynZGb+BIBIidp4y5R783kxmjmQg0ZI4Cq5zLHB2vxuNu4YEZX95qVQ08pJUK0cMkQ5gXOo/wSsCsyIzvLNsOW5mjOACRGAnkJRPtvSdsDNeio0NUJXStc/C4lD6FMqd+5hkmzXoxnA4xKHONFMvlwKBgQDnE71waAieeb3hH4Z1NiEhd+3+OdiK15DJOTGSfZsdB8vZHhfJY3uyBO3JYqELCpSRaQ2WhqSB40IFLo4IGEaTtmrzqd1s7hBrCasC17EoimEWVXZlem/b57PP0IiQ5DmMwNit+LWlKtrV0ffXB0bi0p6qlnw5iUNaDy9Q/cLYfQKBgHZGDNRSXCM741D7WFhkaOEgIJt2zUQXgBeEzMolILR2rjUjGQUz2cP950D1KzBZigBFzHhZF3aPVtfO6WSC/d370ePQlAosxJ+9Obb5Rb2beaMAc5G+XMdGjZpVUZoKa6L5bfWDfVQUu79DuyiZanRcGGKkLCo8rLkWOqP1Y9bvAoGBANS+3uuLO+Q0aC22MRPHLBTVJXR7iwSA1AWU7YxRHWnQXAOEV7iSlPRZLjanQWmqIS4JjlNDOkfLShJLRlcqGF3TdTm5sOQOyYmOEKYHaqEiG3uvxFoYsRXubBtCuJMvsiFnQgmSszfRbB4rojTYgiyMPdcyKW5AvfLKmaMay7Hj
		
	Base64 encoding after obtaining the signature calculation result
	
		GqVFB0ytwEz2Y3uFbluGxDm/AB+STRc1jLzRUS5iaxnm403wgkAHtPjbMvwOM/nOvWzS1Ae5CqcXXd4b0PFN1+UH+uHhoFQwkxjyJ4TTzQZcKGylYvnEML666Y0bt4+TBc/f6AvtokKpdY26KWZ9sgQpIGAVkE63tI5SGWBUt5NdMX+BII5C2NXKumvO1g9GXr0gMPFgvgitiNvca5PKAC4kV8lp3/n3GujqeTg7q2IKZAvbAhKRcpG0+KQhuZOa3RHzecS0Wxk/RZiGEgRHUJqncr1LjzATBuVUspEWG8NNf+DJ7S0SMLsmQIZS+uf+w6j49AB3VyN+KjK18NRoxQ==
		
	Get request URL, Need to URL encode all request parameter values.
		
		https://api.bitms.com/api/v1/order/orders?
		charset=UTF-8
        &encrypt_key=123456789
        &api_key=pFNxpvdQuq9Unv23bhtQVMqI9ybuh3pH9YXf28dRY5MoKP20L74ra3cxgZFrwG13
        &sign=GqVFB0ytwEz2Y3uFbluGxDm%2FAB%2BSTRc1jLzRUS5iaxnm403wgkAHtPjbMvwOM%2FnOvWzS1Ae5CqcXXd4b0PFN1%2BUH%2BuHhoFQwkxjyJ4TTzQZcKGylYvnEML666Y0bt4%2BTBc%2Ff6AvtokKpdY26KWZ9sgQpIGAVkE63tI5SGWBUt5NdMX%2BBII5C2NXKumvO1g9GXr0gMPFgvgitiNvca5PKAC4kV8lp3%2Fn3GujqeTg7q2IKZAvbAhKRcpG0%2BKQhuZOa3RHzecS0Wxk%2FRZiGEgRHUJqncr1LjzATBuVUspEWG8NNf%2BDJ7S0SMLsmQIZS%2Buf%2Bw6j49AB3VyN%2BKjK18NRoxQ%3D%3D
        &version=1.0
        &sign_type=RSA2
        &timestamp=1534382890014
        &format=json
        
	The order is a POST request, and adding content into the body can send a request to get the returned result.
	
	    resJson = "{"status":"ok","data":"UQM8Ry7Tj/oI6CL51nzTKvUgg5xFvNf7ewZwjPp+4nY="}"
	    
	In the returned result,  `data` needs to be decrypted by AES. The key is the same as the key for sending the request. After decrypting the reference field  `encrypt_key` , the final result is obtained: 
	
	    {
        	"status": "ok",
        	"data": "32456743343"
        }
