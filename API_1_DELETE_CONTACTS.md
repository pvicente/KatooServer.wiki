[API](API) ▸ **Delete Contacts API 1**

### DELETE /1/google/contacts/:appid

Delete contacts of appid

### Resource URL
https://katooserver.herokuapp.com/1/google/contacts/:appid

|**Parameters**|   |   |
|:-------------|:--|:--|
|**appid**|required|**String**: Application ID|


### State Machine
|**appid** |**Actions**|
|:-------------|:--|:--|:--|:--|:--|
| Found |  OK Response  |
| Not found | - | 404 Not Found |
 
###OK Response
**JSON**
```
{
 "success": True, 
 "reason": "ok", 
}
```