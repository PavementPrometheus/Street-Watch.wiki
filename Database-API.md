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
}` with a code of 201.

## Retrieving Data
To batch search and display data in the database, you may send a GET request which can contain [query parameters](https://docs.mongodb.com/manual/reference/operator/query/). If any results results are found, all results are returned as a response.

An example of a well formed request for batch retrieval would be 
`GET /pavement JSON {data:1}`

and a response would be

`{results:[{_id:5cb0f1dd29ea30000166f824, data:1}, {_id:_id:5cb0f1dd29ea30000166f825, data:1}]}` with a code of 200.

For individual retrieval of data, sending a GET request directly to a url will return the data
with a matching object id. 

An example of a well formed request for individual retrieval would be 
`GET /pavement/5cb0f1dd29ea30000166f824`

and a response would be

`{result:{_id:5cb0f1dd29ea30000166f824, data:1}}` with a code of 200.
## Updating Data
Updating data can only be done through an individual PATCH request to a specific id. Similar to the creation requests, the JSON must contain query parameters. In this case: "$set". Additional information can be found on the [MongoDB tutorial](https://docs.mongodb.com/manual/tutorial/update-documents/).

An example of a well formed request for updating data would be 
`PATCH /pavement/5cb0f1dd29ea30000166f824 JSON {{"$set":{data:2}}`

and a response would be (containing the object id of the edited data)
`{"id":"5cb0f1dd29ea30000166f824", "href":"/pavement/5cb0f1dd29ea30000166f824"}`

## Deleting Data
To batch delete data in the database, you may send a DELETE request which can contain [query parameters](https://docs.mongodb.com/manual/reference/operator/query/). If any results results are found, all results are deleted, and a messsage is returned as a response.

An example of a well formed request for batch retrieval would be 
`DELETE /pavement JSON {data:1}`

and a response would be
`{message:"Deleted 2 result(s)}` with a code of 200

For individual deletion of data, sending a DELETE request directly to a url will delete the data
with a matching object id. 

An example of a well formed request for individual retrieval would be 
`DELETE /pavement/5cb0f1dd29ea30000166f824`

and a response would be

`{message:"Deleted _id: 5cb0f1dd29ea30000166f824"}` with a code of 200.


More information can be seen on the [API help page](https://github.com/PavementPrometheus/Street-Watch/wiki/Database-API-Help).

# Updates