[API](API) ▸ **Logout API 1**

### DELETE /1/google/:appid

Logout of app in KatooServer

### Resource URL
https://katooserver.herokuapp.com/1/google/:appid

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