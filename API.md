**GET /api/snipp_dogg/**
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

[
    {
        "description": "self referencing Django model",
        "body": "null=True, blank=True)",
        "language": "1",
        "date_created": "2019-10-28T22:38:11Z",
        "date_updated": "2019-10-28T22:38:11Z"
    },

**GET /api/snipp_dogg/detail/1/**
Allow: GET, PUT, PATCH, DELETE, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "description": "self referencing Django model",
    "body": "null=True, blank=True)",
    "language": "1",
    "date_created": "2019-10-28T22:38:11Z",
    "date_updated": "2019-10-28T22:38:11Z"
}

**GET /api/snipp_dogg/user/**
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

[
    {
        "id": 1,
        "profile_description": ""
    },

