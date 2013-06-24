[API](API) ▸ **Update Contact Information**

###PUT /1/google/contacts/:appid

Update a contact information of appid

###Resource URL
https://katooserver.herokuapp.com/1/google/contacts/:appid

|**Parameters**|   |   |
|:-------------|:--|:--|
|**appid**|required|**String**: Application ID|
|**jid**|required|**String**: Bare JID of contact to updated|
|**name**|optional|**String**: Name of contact (Default None -> get from roster)|
|**favorite**|optional|**Boolean**: in favorite group (Not Default if not Present)|

### State Machine
|**appid**|**Status Connected**|**Actions**|
|:-------------|:--|:--|:--|:--|:--|
| Found | T | OK Response  |
| Found | F | 404 Not Found |
| Not found | - | 404 Not Found |
 
###OK Response
**JSON**
```
{
 "success": True, 
 "reason": "ok", 
}
```

###success
True or False

###reason
ok when **success == True** or string message when **success == False**