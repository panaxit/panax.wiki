# Session

## `/api/login`
> Login to the server an create a session

PARAMETERS:

    username
    password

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

## `/api/read`

> Read Entity data
> If not present create output file in filesystem

PARAMETERS:

    catalogName
    controlType
    mode
    lang
    id
    identityKey
    filters
    sorters
    rebuild
    ...

## `/api/create`

## `/api/update`

## `/api/delete`

# Errors

RETURNS:

    {
        "success": false,
        "message": "<ERROR_MESSAGE>"
        "error": {<FULL_ERROR>}
    }