[API](API) ▸ **Google API 1 Get Contacts**

###GET /1/google/contacts/:appid
Get Status of contacts in appid

###Resource URL
https://katooserver.herokuapp.com/1/google/contacts/:appid

|**Parameters**|   |   |
|:-------------|:--|:--|
|**appid**|required|**String**: Application ID|

###Return OK (There are contacts saved for **appid**)
JSON:
```
{
"success": true,
"reason": "ok"
}
```

### 403 Not found
There aren't contacts for **appid**