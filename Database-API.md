# Overview
The Mongodb interface API is implemented in flask and allows for restful access to the contained data. 
The system hosts itself at /pavement and allows for access through the general crud requests of POST GET DELETE and PATCH. 

# Installation and Running

# Interface
The API allows for two main kinds of requests: batch, and individual. 

## Creating Data
For creation of data, both batch and individual requests are handled through the same interface. A POST request containing JSON can be send to /pavement. This will add the received data to the database.

An example of a well formed request would be 
`POST /pavement JSON [{data:1},{data:2}]`

and a response would be

`{
    "href": [
        "/pavement/5cb0f1dd29ea30000166f824",
        "/pavement/5cb0f1dd29ea30000166f825",
    ],
    "id": [
        "5cb0f1dd29ea30000166f824",
        "5cb0f1dd29ea30000166f825",
    ],
    "message": "Inserted 2 documents"
}` with a code of 200.

## Retrieving Data
## Updating Data
## Deleting Data

Specific results from requests can be seen on the [API help page](https://github.com/PavementPrometheus/Street-Watch/wiki/Database-API-Help).

# Updates