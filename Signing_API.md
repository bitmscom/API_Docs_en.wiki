# Signing_API_Requests

## 安全认证

目前关于apikey申请和修改，请在“API管理”页面进行相关操作。其中ApiKey为API 访问密钥，PrivateKey为用户对请求进行签名的密钥（仅申请时可见）。

**重要提示：这两个密钥与账号安全紧密相关，无论何时都请勿向其它人透露。**

## 合法请求结构

请求参数主要包含两部分: 业务参数和公共参数。
1. 公共参数包含

## 签名运算



## 安全认证

目前关于apikey申请和修改，请在“API管理”页面进行相关操作。其中ApiKey为API 访问密钥，PrivateKey为用户对请求进行签名的密钥（仅申请时可见）。

**重要提示：这两个密钥与账号安全紧密相关，无论何时都请勿向其它人透露。**

## 合法请求结构
基于安全考虑，除行情API 外的 API 请求都必须进行签名运算。一个合法的请求由业务参数和公共参数.两部分组成如下：

### 公共请求参数

* 编码格式(charset) : 请求使用的编码格式，如utf-8,gbk,gb2312等
* 内容加密密钥(encrypt_key) : aes密钥, 随机值
* API密钥(api_key) : 用户API密钥
* 数据格式(format) : 仅支持JSON
* 版本(version) : 调用的接口版本，固定为：1.0
* 签名类型(sign_type) : 签名类型，默认RSA256签名
* 时间戳(timestamp) : 发送请求的时间,精确到毫秒
* 业务参数加密串(content) : 由业务参数转换为json之后，aes加密得到.
* 签名串(sign) : 签名计算得出的值，用于确保签名有效和未被篡改, sign不参与签名.

### 业务参数
* 业务参数(content) : 业务请求参数，最大长度不限，除公共参数外所有请求参数都必须放在这个参数中且通过AES加密后传递

## 签名运算和业务参数加密
1. 业务参数加密。下面以下单请求为例

	1 ) 获取业务参数的json字符串
		String content = 
		{
			"api_key": "c821db84-6fbd-11e4-a9e3-c86000d26d7c",
			"symbol": "biex_eth",
			"type": "buy",
			"price": "680",
			"amount": "1.0"
		}
	2 ) 获取内容加密后字符串并添加到请求参数中
		内容加密采用的是AES加密, 加密之后需要添加到公共参数中.
		String encrypt = "123456789";
		String encryptContent = "GErJ7UkNuYyLLUfrtcUI8acYb+C3VBC0e1Eo8rNtNIq0KskWz2bbh3x2U8K7R06bl6ckrd+unm0Ku/LpcCbdByAyrOhxDJx07WwX8TGZvlbQCWYa3Rhh2Fe+yB8QEG0rOplMvhxocAz8NEcfLFHfHjHULsbJqnPn2tl3u5fL79Co9PRSEg/m9SiWcF2KwQJ3XLNypvQ1wfPN/CFitdSAsZ8HfVXtxGOL6DxEfN+nevsEhRawW6+Jfzs0iDQmJi/llSJzEP8LWZm7h6fBitF+zFrN3s5aLFaXQl7vUxKlNvQZTQyySNvTOhlK5oT4SlU/yXmFBDOlL6GNuNXf7Emv5g==";
2. 生成签名

	1 ) 获取请求参数json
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
		
	2 ) 	获取加签字符串
		按照ASCII码的顺序对参数名进行排序(使用 UTF-8 编码，且进行了 URI 编码，十六进制字符必须大写，如‘:’会被编码为'%3A'，空格被编码为'%20')。例如，下面是请求参数的原始顺序，进行过编码后。
		```
		
		https://api.biex.com/api/v1/order/order?
		charset=utf-8
		&encrypt_key=123456789
		&api_key=8z4N6PF7qPD2VisGCgr5CkNzsWpzZRAevgfdTWLmXIeqVtRmfy1wWY4EcblG2hEF
		&format=JSON
		&version=1.0
		&sign_type=RSA2
		&timestamp=1533718828
		&content=GErJ7UkNuYyLLUfrtcUI8acYb+C3VBC0e1Eo8rNtNIq0KskWz2bbh3x2U8K7R06bl6ckrd+unm0Ku/LpcCbdByAyrOhxDJx07WwX8TGZvlbQCWYa3Rhh2Fe+yB8QEG0rOplMvhxocAz8NEcfLFHfHjHULsbJqnPn2tl3u5fL79Co9PRSEg/m9SiWcF2KwQJ3XLNypvQ1wfPN/CFitdSAsZ8HfVXtxGOL6DxEfN+nevsEhRawW6+Jfzs0iDQmJi/llSJzEP8LWZm7h6fBitF+zFrN3s5aLFaXQl7vUxKlNvQZTQyySNvTOhlK5oT4SlU/yXmFBDOlL6GNuNXf7Emv5g==
	    
	    ```
	
	3 ) 进行RSA256签名
		签名密钥(PrivateKey)
		
		```
		
		MIIEvgIBADANBgkqhkiG9w0BAQEFAASCBKgwggSkAgEAAoIBAQDG+2iFh3W8nhrqzuKqSULmSCRtzo9hePnJ0HTuRvwdNxCrQFqKVoQinFO+nMchuKwJaDrz3jpvxxSsQiauw/t8NVfWFCFUh4iz7iuqiSG3rCYONIq3jcjgmc/gc7IJJdsq8DJw+Q74bm0H8PJ/7UE6Jz65hSOiOVAGWHIB7xKiFHHVwRzZwKFdhZsXv5u0aKQCtrOsVaeZ43i07HKPkTrqrZ0sqfayUefr5PitT1LM6jaBZxbw4kWc8CKDdv9prmQo5OUwc6MAE9EopydDJnRiYSIoPbx7je6opi9U5d319CN9y+CSAuucDNXdCE8ExgYKWeb9eScPO7b2fDDXftanAgMBAAECggEAZCtsEsx+mNV+93Xu5Yq8AvGOZTj3NTqRhOdL9igGAy8VVSCwc7PaERJhljOWi4NMF/BAvUPCZ0LxRUaH8rL2hzDTZxH7NXKFfw8HLHKcZrpi7gPFUWIvHeJQo82acsB79MG2oui+gJIWkUjay0vE6mGXUg2UQrZXctpTimWwG6cKfcSRjhwhAnYvp5yJaisRr9LAJnjDpt8QjKyFOg7QCohmL3afiqs6GqFvXfMwcuQhHcKHpCya4CEXIQtnBWhgaH9H0/2NERxjZaNEZVH9DRREQaGhR7ZAESKbetW9yJuMpWBsKpwV/ol+smUAy+9M3VteoWBxrft1EKa8/UYGAQKBgQD8ZueCurmpMJLrhJSc+Ac8y3ZL+XJIWVnHx7ThidzZVDHl6rZAHh3LV7Es8TKZUFRtDur5N/aygI40jIMawC0s9DqeDYwH4NbBClDpnYWSf3YjwfNPgFRY2Tuv+Ha6D1QfZRH/zbnVmlv5GyumCb48ZFM1OCQUefEombQfEyFc2QKBgQDJ0Y6+egxQlQ4bWvT7NSUZCkY9iji1qguetZ64sxzWlwndEBFkoQggAnu53J65MPEBzBgCG9X6zXQfm85WQRkhuIQpMMSWSl6sSP5DiiQ3T0q0PEgrG9F8bRFCTGi93H8TPGFYnH430UacOwFCjGktncStU53s+j+bbbLbmx+ffwKBgHjXh8XmQleHov/RlRlmAokP3I5ZWmbbKInmymolCDChB9bNPf6KrLcbP/+FZzVR6Wnhd4xkR9+EfxEXqPlYwwg/0gSz9bQb6JW5q619tmLCVbye8i/BACEduF7ytV01U5BIYoq3Y16qLZihco9nIMZnPhM/0r5e95/5nuw1y4ZZAoGBAI2zjHUi/oiJz4jXeVD0RKLrOtw0s5Kh3VzHCrWGVUY6cFt9z6iHBExtUe/y/qLqwR1Q7r50Su642MLkw6B+PqYVhv3g1vbrKsPu0FAdq0YGb15TQRy7gH/LmKWjPpuoOLUJ3RO5dUm9r8U8DKtsKOE1eAV2w1jDcGuyPzXAGhkDAoGBAPJm5qlO07jyVTO/EgqVcz7nSnhLmH0phkL47M0NABVf/t07ZykfAixMnmxVcK8e6pnVJuH2yNIWIYSyziQa5Zck/nz/Fmw1XFLB8hkk93KIda63EFq3z1ZtnQjebL/VPV9RzAlVt7PhPk/3hez6qeHPcyEJDabfQETVIkORoAvb
		
		```
		得到签名计算结果后进行Base64编码
		hNEVpJ+iaYiZjUK+9JCawllBac7TiUbLwwHMeY91JmotedKGhXtPggMhuumgJ13FrFbLefV2cPkMAY+IN8I9OEN7afaoe/xTWjhsqsuHixOYP0hYIwlCdJ8ARD6wHs6RlZ54I5GOZreqUXJtwQvsfgV2SN5yvUj5gGahYWMEZdSt10HAD1Pk+10AuFzDmLcOQtqaVUDQh2SADX1hm7yVM/AA/45M+8ekqiq/r7dUmktx1QvR2NzOs/yKMY9r94H/DfjsmhPWwCa3xbGHIRAjbq1WPAXE0QJKmRq0f0zC118194FK5X1fJUJ8fOo2U8Jqqqw/kRIiQRHWSlAvAcEWBaNgrcJ7flzcywEjX1Cgrv3CWHmASetFR17ThFWccPK0K6B2j0FV17hhkucI9fZRoTW5dtcaH04ItYBTDhwnIJAjvE8/Xqk5Q0KQ5JBDD9lk9z1DzNagGqHhbKoYp7ud+LV4nDZQMrdlXA6imsQuLqOZ8mmW81Lwt2NFKe/Q9yR08mJBtqLnR6zVJRIy/8pn1sqd8KbrVsWPu642zYOq2HgHnhtq3KrDM7WSLKWyENKJB0tzKLPA3YxBNSrEV3eCYDnLF8OHW/816/+6wRcKoJn+PmaBYoNnjocCfyF82ZdZu+ERywNkycJ1Vcl84YtUJKK8NfYLYDPZ0Ll6DIV3at1r/Ubx0w1nyZ5TA+F87P1Hgd3zb4zIqBhT+3+jV/3XDLrBWWOHe8hsTXbJY/f3lup37RjxjiqoUfzeNeQkVzyaMqhdExriuoRTkjXeQWP1g/qPIHsuoc2uPhN0NTbsD3cUIlvgdXtH+AtEubpaP8NIiGVWKJCVsZIgc24glbW49hclBlFJlyEhrwYEftFDBHCoxmsVPQ2FtPorOj2cBBwajbJidhOFxMePGAyPt4R/Vg8acDPxcKGMCvmvesXGv79AE8zkn9I6UOjrVSXbmvhtvg0uPwRyDiKNf1DmuUqmWLCaL8dFBW37crJmvZWfm/Y=
		将上述值作为参数sign的取值添加到 API 请求中。 将此参数添加到请求时，必须将该值进行 URI 编码。
		最终，发送到服务器的 API 请求应该为：
		```
		
		https://api.biex.com/api/v1/order/order?
		charset=utf-8
		&encrypt_key=123456789
		&api_key=8z4N6PF7qPD2VisGCgr5CkNzsWpzZRAevgfdTWLmXIeqVtRmfy1wWY4EcblG2hEF
		&format=JSON
		&version=1.0
		&sign_type=RSA2
		&timestamp=1533718828
		&content=GErJ7UkNuYyLLUfrtcUI8acYb+C3VBC0e1Eo8rNtNIq0KskWz2bbh3x2U8K7R06bl6ckrd+unm0Ku/LpcCbdByAyrOhxDJx07WwX8TGZvlbQCWYa3Rhh2Fe+yB8QEG0rOplMvhxocAz8NEcfLFHfHjHULsbJqnPn2tl3u5fL79Co9PRSEg/m9SiWcF2KwQJ3XLNypvQ1wfPN/CFitdSAsZ8HfVXtxGOL6DxEfN+nevsEhRawW6+Jfzs0iDQmJi/llSJzEP8LWZm7h6fBitF+zFrN3s5aLFaXQl7vUxKlNvQZTQyySNvTOhlK5oT4SlU/yXmFBDOlL6GNuNXf7Emv5g==
		&sign=hNEVpJ+iaYiZjUK+9JCawllBac7TiUbLwwHMeY91JmotedKGhXtPggMhuumgJ13FrFbLefV2cPkMAY+IN8I9OEN7afaoe/xTWjhsqsuHixOYP0hYIwlCdJ8ARD6wHs6RlZ54I5GOZreqUXJtwQvsfgV2SN5yvUj5gGahYWMEZdSt10HAD1Pk+10AuFzDmLcOQtqaVUDQh2SADX1hm7yVM/AA/45M+8ekqiq/r7dUmktx1QvR2NzOs/yKMY9r94H/DfjsmhPWwCa3xbGHIRAjbq1WPAXE0QJKmRq0f0zC118194FK5X1fJUJ8fOo2U8Jqqqw/kRIiQRHWSlAvAcEWBaNgrcJ7flzcywEjX1Cgrv3CWHmASetFR17ThFWccPK0K6B2j0FV17hhkucI9fZRoTW5dtcaH04ItYBTDhwnIJAjvE8/Xqk5Q0KQ5JBDD9lk9z1DzNagGqHhbKoYp7ud+LV4nDZQMrdlXA6imsQuLqOZ8mmW81Lwt2NFKe/Q9yR08mJBtqLnR6zVJRIy/8pn1sqd8KbrVsWPu642zYOq2HgHnhtq3KrDM7WSLKWyENKJB0tzKLPA3YxBNSrEV3eCYDnLF8OHW/816/+6wRcKoJn+PmaBYoNnjocCfyF82ZdZu+ERywNkycJ1Vcl84YtUJKK8NfYLYDPZ0Ll6DIV3at1r/Ubx0w1nyZ5TA+F87P1Hgd3zb4zIqBhT+3+jV/3XDLrBWWOHe8hsTXbJY/f3lup37RjxjiqoUfzeNeQkVzyaMqhdExriuoRTkjXeQWP1g/qPIHsuoc2uPhN0NTbsD3cUIlvgdXtH+AtEubpaP8NIiGVWKJCVsZIgc24glbW49hclBlFJlyEhrwYEftFDBHCoxmsVPQ2FtPorOj2cBBwajbJidhOFxMePGAyPt4R/Vg8acDPxcKGMCvmvesXGv79AE8zkn9I6UOjrVSXbmvhtvg0uPwRyDiKNf1DmuUqmWLCaL8dFBW37crJmvZWfm/Y=
		
		```
