# API endpoints 

## Session

### *POST* `/api/session/login`
> Login to the server an create a session

PARAMETERS:

- `username`
- `password`

RETURNS:

    {
        "success": true,
        "action": "login",
        "data": <SESSION_INFO>
    }


### *GET* `/api/session/logout`
> Logout from the server an delete current session

RETURNS:

    {
        "success": true,
        "action": "logout"
    }


### *GET* `/api/session/info`
> Get current session's info (used for session persistency in client-side)

RETURNS:

    {
        "success": true,
        "action": "info",
        "data": <SESSION_INFO>
    }

### *GET* `/api/session/sitemap`
> Get sitemap for logged user

RETURNS:

    {
        "success": true,
        "action": "sitemap",
        "data": [ <SITEMAP> ]
    }


## Build (for: *extjs*)

### *GET* `/api/build`

> Build Entity GUI

PARAMETERS:

- \* `catalogName`
- `output`
- `rebuild`
- `getData`
- `getStructure`
- `controlType`
- `mode`
- ...

WIP

## CRUD  (for: *html, extjs, angularjs*)

### *GET* `/api/read`

> Read Entity DATA

PARAMETERS:

- \* `catalogName`
- `output`
- `rebuild`
- `getData`
- `getStructure`
- `controlType`
- `mode`
- ...

WIP

### *POST* `/api/create`

WIP

### *PUT* `/api/update`

WIP

### *DELETE* `/api/delete`

WIP

## Errors

RETURNS:

    {
        "success": false,
        "message": "<ERROR_MESSAGE>"
        "error": {<FULL_ERROR>}
    }