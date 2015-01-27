# Session

## `/api/login`
> Login to the server an create a session

PARAMETERS:

- `username`
- `password`

RETURNS:

    {
        "success": true,
        "data": {
            "userId": "<USER_ID>"
        }
    }


## `/api/logout`
> Logout from the server an delete current session

RETURNS:

    {
        "success": true
    }

## `/api/sitemap`
> Get sitemap for logged user

RETURNS:

    {
        "success": true,
        "data": [ <SITEMAP> ]
    }

# CRUD

## `/api/build`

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

## `/api/read`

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

## `/api/create`

WIP

## `/api/update`

WIP

## `/api/delete`

WIP

# Errors

RETURNS:

    {
        "success": false,
        "message": "<ERROR_MESSAGE>"
        "error": {<FULL_ERROR>}
    }