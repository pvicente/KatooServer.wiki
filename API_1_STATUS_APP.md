[API](API) ▸ **Status API 1**
###GET /1/google/:appid

Resource connection status of appid

###Resource URL
https://katooserver.herokuapp.com/1/google/:appid

|**Parameters**|   |   |
|:-------------|:--|:--|
|**appid**|required|**String**: Application ID|

### State Machine
|**appid**|**Connected**|**Actions**|
|:-------------|:--|:--|:--|:--|:--|
| Found | T | OK Response  |
| Found | F | 404 Not Found |
| Not found | - | 404 Not Found |

###OK Response

**JSON**
```
{
 "resource_connected": True
}
```