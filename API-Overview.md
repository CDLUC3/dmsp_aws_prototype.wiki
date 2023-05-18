[<- Home](home)

# Table of Contents
- [Authorization](#authorization)
- [Standard Headers](#standard-headers)
- [Response Structures](#response-structures)
- [Error Code](#error-codes)
- [Pagination](#pagination)
- [Available Endpoints](#available-endpoints)
  - [UI Support](#ui-support)
    - Search Funders - `GET /funders?search=term`
    - Search Affiliations - `GET /orgs?search=term`
    - Search Repositories - `GET /repositories?search=term`
    - Get Contributor Roles - `GET /contributor_roles`
    - Get Awards - `GET /awards/crossref/{funder_id}`, `/awards/nih`, and `/awards/nsf`
    - Upload Narrative PDF - `POST /narratives`
    - Download Narrative PDF - `GET /narratives/{narrative_id}`
    - Get all Work in Progress for a user - `GET /wips?owner=foo@bar.com`
    - Create a Work in Progress - `POST /wips`
    - Get a Work in Progress - `GET /wips/{wip_id+}`
    - Update a Work in Progress - `PUT /wips/{wip_id+}`
    - Delete a Work in Progress - `DELETE /wips/{wip_id+}`
    - Get Current User - `GET /me`
  - [Data Management Plans](#data-management-plans)
    - Validate a DMP (JSON) - `POST /dmps/validate`
    - Get a DMP - `GET /dmps/{dmp_id}`
    - Create a DMP - `POST /dmps`
    - Update a DMP - `PUT /dmps/{dmp_id}`
    - Tombstone a DMP - `DELETE /dmps/{dmp_id}`
- [Future Endpoints](#forthcoming-endpoints)
- [Example of DMP JSON Metadata](#examples-of-dmp-json-metadata)
- [Explanation of DMP JSON Contents](#explanation-of-dmp-json-contents)

You can visit our [OpenAPI specification](https://dmphub-dev.cdlib.org/api-docs#/) page to explore the API functionality.

# Authorization

The API supports the OAuth2 `client_credentials` grant flow. You need to call the `oauth2/token` endpoint. Like this:
```
curl -v -H 'Authorization: Basic BASE64(client_id:client_secret)' / 
        -H 'Content-Type: application/x-www-form-urlencoded' /
        -d 'grant_type=client_credentials&scope=https://api.dmphub-dev.cdlib.org/dev.read https://api.dmphub-dev.cdlib.org/dev.write' /
   https://auth.api.dmphub-dev.cdlib.org/oauth2/token
```
Where `BASE64(client_id:client_secret)` is your client_id and client_secret separated by a colon and encoded as Base64. Here is an example of how to do that in ruby:
```
encoded = Base64.strict_encode64("#{client_id}:#{client_secret}")
```

Available Scopes:
- `https://api.dmphub-dev.cdlib.org/dev.read`
- `https://api.dmphub-dev.cdlib.org/dev.write`
- `https://api.dmphub-dev.cdlib.org/dev.delete`
- `https://api.dmphub-dev.cdlib.org/dev.upload`

Once you have a valid access_token, you will need to supply it in the Authorization header. For example: `Authorization: Bearer [token]`

[<- Top](#table-of-contents)

# Standard Headers

Aside from the `Authorization` header required by any endpoint that requires a Scope, you should also include and 'Accept' header and a 'Content-Type' header. The values for both are always `application/json` unless otherwise noted.

# Response structures

All API responses are structured in a standard format:
```
{
  "status":200,
  "requested":"/funders?search=NIH",
  "requested_at":"2023-02-08T18:49:45621UTC",
  "total_items":1,
  "page":1,
  "per_page":25,
  "items": [],
  "errors": []
}
```

A successful response will include a 'status' of 2xx and entries in the 'items' array. Error responses with include a 'status' or 4xx or 5xx (depending on the error) and entries in the 'errors' array.

The examples below would all be included in the 'items' array of the response. We omit the standard response structure from these examples for the sake of brevity.

[<- Top](#table-of-contents)

# Error Codes


# Pagination

The standard response includes information to help you traverse the possible results from the endpoint. 
- `total_items` provides you with the number of potential records available from the endpoint.
- `page` the current page you are on
- `per_page` the number of items included on the page
- `first` a link to the first page (assuming there are more than 1 page)
- `last` a link to the last page (assuming there are more than 1 page)
- `prev` a link to the prior page (assuming there are more than 1 page and you are not on the 1st page)
- `next` a link to the next page (assuming there are more than 1 page and you are not on the last page)

For endpoints that allow it, you can specify the total number of items `per_page` you would like to receive (default: 25, maximum: 250) and which `page` (default: 1) you would like to receive. For example: `endpoint?page=3&per_page=100`

[<- Top](#table-of-contents)

# Available endpoints

## UI Support

The following endpoints are meant to support UI pages for the DMPHub/DMPTool. They provide read only information for typeahead and select fields.

### GET api.dmphub-dev.cdlib.org/funders?search=name

Allows you to search the list of available funder organizations. 

- Required Scope: `https://api.dmphub-dev.cdlib.org/dev.read`
- Query Param(s): `search` expects the name, acronym, or domain of the funder (e.g. 'National Institutes of Health', 'NIH' or 'nih.gov')
- Successful Response Code: 200

Example of the `items` array for a successful response:
```
[
  {
    "name": "National Institutes of Health (nih.gov)",
    "weight": 3,
    "funder_id": {
"identifier": "https://api.crossref.org/funders/100000002",
"type": "fundref"
    },
    "funder_api": "api.dmphub-dev.cdlib.org/awards/nsf",
    "funder_api_query_fields": [
      { "label": "Award id", "query_string_key": "project" },
      { "label": "PI names", "query_string_key": "pi_names" },
      { "label": "Title keywords", "query_string_key": "title" },
      { "label": "Award year", "query_string_key": "years" }
    ],
    "funder_api_guidance": "Please enter an award id or a combination of title keywords, PI names and the award year."
  },
  {
    "name": "National Science Foundation (nsf.gov)",
    "funder_id": {
"identifier": "https://api.crossref.org/funders/10000001",
"type": "fundref"
    }
  }
]
```

Note the first example contains `funder_api` fields. The presence of these fields indicates that you can query the funder to help find a research project proposal. This can aid in the automated population of DMP metadata.

## GET api.dmphub-dev.cdlib.org/orgs?search=name

Allows you to search the list of available organizations and institutions. 

- Required Scope: `https://api.dmphub-dev.cdlib.org/dev.read`
- Query Param(s): `search` expects the name, acronym, or domain of the funder (e.g. 'California Digital Library', 'CDL' or 'cdlib.org')
- Successful Response Code: 200

Example of the `items` array for a successful response:
```
[
  {
    "name": "California Digital Library (cdlib.org)",
    "weight": 2,
    "affiliation_id": {
"identifier": "https://ror.org/03yrm5c26",
"type": "ror"
    }
  }
]
```

## GET api.dmphub-dev.cdlib.org/repositories?search=blah

Allows you to search the list of available research output repositories. 

- Required Scope: `https://api.dmphub-dev.cdlib.org/dev.read`
- Query Param(s): `search` expects the name or domain of the repository (e.g. 'Dryad' or 'data dryad.org')
- Successful Response Code: 200

Example of the `items` array for a successful response:
```
[
  {
    "title": "Dryad",
    "description": "Dryad is an international repository of data …",
    "url": "https://datadryad.org",
    "weight": 1,
    "dmproadmap_host_id": {
      "identifier": "https://www.re3data.org/repository/r3d100000044",
      "type": "url"
    }
  }
]
```

## GET api.dmphub-dev.cdlib.org/contributor_roles

Allows you to search the list of available contributor roles. 

- Required Scope: `https://api.dmphub-dev.cdlib.org/dev.read`
- Successful Response Code: 200

Example of the `items` array for a successful response:
```
[
  { 
    "label": "Data Manager",
    "value": "https://credit.niso.org/contributor-roles/data_curation"
  },
  { 
    "default": "true",
    "label": "Principal Investigator",
    "value": "https://credit.niso.org/contributor-roles/investigation"
  }
]
```

Note the default role will contain a ‘default’ entry and each entry contains a ‘label’ to display to the user.

## GET api.dmphub-dev.cdlib.org/awards/crossref/{funder_id}

- Required Scope: `https://api.dmphub-dev.cdlib.org/dev.read`
- Path Param(s): `funder_id` should match the Crossref funder id returned by a result from `api.dmphub-dev.cdlib.org/funders`
- Query Param(s): Either a project/award id OR a combination of title keywords, PI names and award year must be specified. 
  - `project` a project id or award id that is relevant to the funder (e.g. `project=1R0134BC1531`)
  - `keyword` param should contain keywords that can be used to help search the project title and description (e.g. `keyword=particle+physics`) 
  - `pi_names` the names of the principal investigators (PIs) (e.g. `pi_names=Jane+Doe,Smith,John+A.+Jones`)
  - `years` the year that the award was granted (e.g. `years=2022,2023`)
- Successful Response Code: 200

The ‘funder_id’ in the path should match the Crossref funder id value for the funder record For example: `10.12345/10000002`. 

Note that this endpoint is intended to be used in conjunction with the `GET api.dmphub-dev.cdlib.org/funders?search=name` endpoint which will return the call for this endpoint. The `api_query_fields` returned by that endpoint will contain the exact list of available query string parameters along with labels to display in the UI when collecting user input for the parameters. See it's documentation for more details. 

Example of the `items` array for a successful response:
```
[
  {
    "funding": {
      "title": "Example Research Project",
      "description": "Lorem ipsum ...",
      "dmproadmap_opportunity_number": "ABC123",
      "dmproadmap_project_number": "zyx987",
      "start": "2023-09-13",
      "end": "2026-01-01",
      "grant_id": {
        "identifier": "u3h93h35t435t",
        "type": "other"
      }
    },
    "contact": {
      "name": "Smith, John",
      "mbox": "jsmith@example.com",
      "contact_id": {
        "identifier": "https://orcid.org/0000-0000-0000-000Y",
        "type": "orcid"
      },
      "dmproadmap_affiliation": {
        "name": "California Digital Library (cdlib.org)",
        "affiliation_id": {
          "identifier": "https://ror.org/03yrm5c26",
          "type": "ror"
        }
      }
    },
    "contributor": [
      {
        "name": "Smith, John",
        "contributor_id": {
          "identifier": "https://orcid.org/0000-0000-0000-000Y",
          "type": "orcid"
        },
        "roles": [
          "http://credit.niso.org/contributor-roles/data_curation"
        ], 
        "dmproadmap_affiliation": {
          "name": "California Digital Library (cdlib.org)",
          "affiliation_id": {
            "identifier": "https://ror.org/03yrm5c26",
            "type": "ror"
          }
        }
      },
      {
        "name": "Doe, Jane",
        "contributor_id": {
          "identifier": "https://orcid.org/0000-0000-0000-000X",
          "type": "orcid"
        },
        "roles": [
          "http://credit.niso.org/contributor-roles/investigation"
        ], 
        "dmproadmap_affiliation": {
          "name": "California Digital Library (cdlib.org)",
          "affiliation_id": {
            "identifier": "https://ror.org/03yrm5c26",
            "type": "ror"
          }
        }
      }
    ]
  }
]
```

Note that the items returned by this endpoint are meant to facilitate the pre-population of a DMP metadata record.

## GET api.dmphub-dev.cdlib.org/awards/nih

Same as `awards/crossref/{funder_id}` above. This endpoint requires the scope, accepts the same query parameters and returns results in the same format. It does not require a `funder_id` as part of the path.

Note that this endpoint is intended to be used in conjunction with the `GET api.dmphub-dev.cdlib.org/funders?search=name` endpoint which will return the call for this endpoint. See it's documentation for more details.

## GET api.dmphub-dev.cdlib.org/awards/nsf

Same as `awards/crossref/{funder_id}` above. This endpoint requires the scope, accepts the same query parameters and returns results in the same format. It does not require a `funder_id` as part of the path.

Note that this endpoint is intended to be used in conjunction with the `GET api.dmphub-dev.cdlib.org/funders?search=name` endpoint which will return the call for this endpoint. See it's documentation for more details.

## GET /dmps/narrative/{narrative_id+}

Retrieves the DMP narrative document.

- Required Scope: N/A - this endpoint is publicly accessible
- Path Param(s): `narrative_id` the ID of the document (e.g. `abcdefg987654.pdf`)
- Header(s): You should specify `Accept: application/pdf`
- Successful Response Code: 200

Note that this endpoint will return an HTTP 404 if the document does not exist. 

You can tell if a DMP ID (or work in progress DMP) has a narrative document by the presence of the `dmproadmap_related_identifiers` array with an entry for `"descriptor": "is_metadata_for"` and `"work_type": "output_management_plan"`. That entry will contain the URL for this endpoint.

### POST api.dmphub-dev.cdlib.org/narratives

- Required Scope: `https://api.dmphub-dev.cdlib.org/dev.upload`
- Headers(s): `Content-Type` should be `multipart/form-data`
- Body: The binary PDF document
- Successful Response Code: 201

Example of the `items` array for a successful response will include the new download URL for the PDF document:
```
{
  "dmproadmap_related_identifiers": [
    {
      "descriptor": "is_metadata_for",
      "work_type": "output_management_plan",
      "type": "url",
      "identifier": "https://api.dmphub-dev.cdlib.org/narratives/83t838t83t.pdf"
    }
  ]
}
```

### GET api.dmphub-dev.cdlib.org/wips

Fetch all of the Work In Progress (WIP) DMPs for the owner.

- Required Scope: `https://api.dmphub-dev.cdlib.org/write`
- Query String Parameters: The owner of the WIP (e.g. `owner=you@example.com`)
- Successful Response Code: 200

Example of an item within the `items` array of a successful response:
```
{
  "dmp": {
    "contact": {
      "name": "Doe, Jane A.",
      "mbox": "jdoe@example.com",
      "dmproadmap_affiliation": {
        "name": "University of Exampleland",
        "affiliation_id": {
          "identifier": "https://ror.org/zzz000z",
          "type": "ror"
        }
      },
      "contact_id": {
        "identifier": "https://orcid.org/0000-0000-0000-000X",
        "type": "orcid"
      }
    },
    "contributor": [
      {
        "name": "Doe, Jane A.",
        "mbox": "jdoe@example.com",
        "dmproadmap_affiliation": {
          "name": "University of Exampleland",
          "affiliation_id": {
            "identifier": "https://ror.org/zzz000z",
            "type": "ror"
          }
        },
        "contributor_id": {
          "identifier": "https://orcid.org/0000-0000-0000-000X",
          "type": "orcid"
        }
      }
    ],
    "dataset": [
      {
        "distribution": [
          {
            "host": {
              "title": "Dryad",
              "description": "Dryad is an international repository of data …",
              "url": "https://datadryad.org",
              "dmproadmap_host_id": {
                "identifier": "https://www.re3data.org/repository/r3d100000044",
                "type": "url"
              }
            },
            "personal_data": "yes",
            "sensitive_data": "no",
            "title": "Recordings of crickets in late summer",
            "type": "image"
          }
        ]
      }
    ],
    "dmphub_owner": {
      "mbox": "you@example.com"
    },
    "dmphub_wip_id": {
      "identifier": "20230518H654GE9M",
      "type": "other"
    },
    "dmproadmap_privacy": "public",
    "dmproadmap_related_identifiers": [
      {
        "work_type": "output_management_plan",
        "descriptor": "is_metadata_for",
        "identifier": "https://api.dmphub-dev.cdlib.org/narratives/12345abcdef.pdf",
        "type": "url"
      }
    ],
    "project": [
      {
        "title": "string",
        "description": "The research project abstract",
        "start": "2023-04-15",
        "end": "2024-04-01",
        "funding": [
          {
            "name": "National Institutes of Health (nih.gov)",
            "funder_id": {
              "identifier": "https://api.crossref.org/funders/100000002",
              "type": "fundref"
            },
            "dmproadmap_opportunity_number": "The research project abstract",
            "dmproadmap_award_amount": "The research project abstract",
            "dmproadmap_project_number": "The research project abstract",
            "grant_id": {
              "identifier": "https://example.com/awards/12345",
              "type": "url"
            }
          }
        ]
      }
    ],
    "title": "string"
  }
}
```

### POST api.dmphub-dev.cdlib.org/wips

Save a Work In Progress (WIP) DMP. This endpoint allows us to save incomplete DMPs

- Required Scope: `https://api.dmphub-dev.cdlib.org/write`
- Body: The should contain the DMP metadata. The minimum amount of information to create a WIP is `{"dmp":{"title":"Test DMP","dmphub_owner":{"mbox":"you@example.com"}}`. 
- Successful Response Code: 201

This endpoint will return the DMP metadata you sent along with a new property called `dmphub_wip_id` which can be used to perform GET, PUT and DELETE actions against the WIP ID.

See the example response from `GET /wips` above for to see what the response from this method will look like.

### GET api.dmphub-dev.cdlib.org/wips/{wip_id+}

Fetch a Work In Progress (WIP) DMP by it's id.

- Required Scope: `https://api.dmphub-dev.cdlib.org/write`
- Path: `wip_id` should match the `dmphub_wip_id` value
- Successful Response Code: 200

See the example response from `GET /wips` above for to see what the response from this method will look like.

### PUT api.dmphub-dev.cdlib.org/wips/{wip_id+}

Update a Work In Progress (WIP) DMP. This endpoint allows us to save changes to an incomplete DMP

- Required Scope: `https://api.dmphub-dev.cdlib.org/write`
- Path: `wip_id` should match the `dmphub_wip_id` value
- Body: The should contain the DMP metadata. The minimum amount of information to create a WIP is `{"dmp":{"title":"Test DMP","dmphub_owner":{"mbox":"you@example.com"}}`. 
- Successful Response Code: 200

See the example response from `GET /wips` above for to see what the response from this method will look like.

### DELETE api.dmphub-dev.cdlib.org/wips/{wip_id+}

Delete a Work In Progress (WIP) DMP. 

- Required Scope: `https://api.dmphub-dev.cdlib.org/delete`
- Path: `wip_id` should match the `dmphub_wip_id` value
- Successful Response Code: 200

A successful response will return an empty `items` array.

### GET api.dmphub-dev.cdlib.org/me

Fetch the currently signed in user's info to assist with the pre-population of form fields.

This endpoint only ever returns the currently signed in user’s information. 
**NOTE: It currently only returns the ‘canned’ data in the example.**

- Required Scope: `https://api.dmphub-dev.cdlib.org/dev.read`
- Successful Response Code: 200

Example of the `items` array for a successful response:
```
[
  {
    "name": "Doe, Jane",
    "mbox": "jane.doe@example.com",
    "user_id": {
      "identifier": "https://orcid.org/0000-0000-0000-000X",
      "type": "orcid"
    },
    "affiliation": {
      "name": "California Digital Library (cdlib.org)",
      "affiliation_id": {
        "identifier": "https://ror.org/03yrm5c26",
        "type": "ror"
      }
    } 
  }
]
```

## Data Management Plans

The following endpoints supply CRUD operations for DMP ID records.

### GET api.dmphub-dev.cdlib.org/dmps/{dmp_id}

Returns the specified DMP ID metadata.

- Required Scope: N/A - this endpoint is publicly accessible
- Path Param(s): `dmp_id` is the DMP's DMP ID without it's protocol (e.g. `10.12345/ABC123` or `doi.org/10.12345/ABC123`)
- Query Param(s): `version` is the version's date-time stamp (e.g. `2023-02-01T13:09:03+00:00`). 
- Successful Response Code: 200

A successful response will include the full DMP ID metadata. Note that if no `version` is specified the latest version will be returned.

See [the DMP ID examples](#full-dmp-metadata) below for an example response.

### POST api.dmphub-dev.cdlib.org/dmps

Registers a new DMP ID.

- Required Scope: `https://api.dmphub-dev.cdlib.org/dev.write`
- Body: The should contain the DMP ID metadata see [the DMP ID examples](#full-dmp-metadata) below for an example.
- Successful Response Code: 201

A successful response will include the full DMP ID metadata. The `dmp_id` entry will contain the newly registered DMP ID.

See [the DMP ID examples](#full-dmp-metadata) below for an example response.

### POST api.dmphub-dev.cdlib.org/dmps/validate

Validates the DMP ID metadata.

- Required Scope: N/A - this endpoint is publicly accessible
- Body: The should contain the DMP ID metadata see [the DMP ID examples](#full-dmp-metadata) below for an example.
- Successful Response Code: 200

A successful response will include 'The JSON is valid' in the `items` array. An error will include detailed information about what was wrong with the JSON in the `errors` array

### PUT api.dmphub-dev.cdlib.org/dmps/{dmp_id}

Update the specified DMP ID metadata

- Required Scope: `https://api.dmphub-dev.cdlib.org/dev.write`
- Path Param(s): `dmp_id` is the DMP's DMP ID without it's protocol (e.g. `10.12345/ABC123` or `doi.org/10.12345/ABC123`) 
- Body: The should contain the DMP ID metadata see [the DMP ID examples](#full-dmp-metadata) below for an example.
- Successful Response Code: 200

A successful response will include the full DMP ID metadata. The `dmphub_versions` array will contain the links to all prior versions.

See [the DMP ID examples](#full-dmp-metadata) below for an example response.

### DELETE api.dmphub-dev.cdlib.org/dmps/{dmp_id}

Tombstone the specified DMP ID

- Required Scope: `https://api.dmphub-dev.cdlib.org/dev.delete`
- Path Param(s): `dmp_id` is the DMP's DMP ID without it's protocol (e.g. `10.12345/ABC123` or `doi.org/10.12345/ABC123`) 
- Successful Response Code: 200

A successful response will include the full DMP ID metadata. 

See [the DMP ID examples](#full-dmp-metadata) below for an example response.

[<- Top](#table-of-contents)

# Forthcoming endpoints

## PUT api.dmphub-dev.cdlib.org/dmps/{dmp_id}/narrative

Uploads a DMP narrative document (preferably as PDF). 

- Required Scope: `https://api.dmphub-dev.cdlib.org/dev.upload`
- Path Param(s): `dmp_id` the DMP ID you are uploading the document for. Do not include the protocol (e.g. `doi.org/10.12345/ABC123`)
- Header(s): You should specify `Content-Type: application/pdf`
- Successful Response Code: 200

A successful response will contain the [full DMP metadata](#full_dmp_metadata) with the addition of the PDF document as an entry to the `dmproadmap_related_identifiers` with a `descriptor` of 'is_metadata_for'. For example:
```
{
  "dmproadmap_related_identifiers": [
    {
      "descriptor": "is_metadata_for",
      "work_type": "output_management_plan",
      "type": "url",
      "identifier": "https://api.dmphub-dev.cdlib.org/dmps/10.12345/ABC123/narrative"
    }
  ]
}
```

[<- Top](#table-of-contents)

# Examples of DMP JSON metadata

The DMP JSON format this system uses is based on the [RDA Common Metadata Standard](https://github.com/RDA-DMP-Common/RDA-DMP-Common-Standard) to describe DMP metadata.

The following are examples of a minimal and a complete DMP JSON object. 

See the [explanation of DMP JSON contents](#explanation-of-dmp-json-contents) below for an explanation of each of these fields.

The following is an example of the bare minimum amount of metadata needed for a valid DMP ID:
```
{
  "dmp": {
    "title": "Example Research Project",
    "modified": "2022-11-14T22:18:18Z",
    "created":"2021-11-08T19:06:04Z",
    "contact": {
      "name": "Doe PhD., Jane A.",
      "dmproadmap_affiliation": {
        "name": "California Digital Library (cdlib.org)",
        "affiliation_id": {
          "type": "ror",
          "identifier": "https://ror.org/03yrm5c26"
        }
      },
      "mbox": "jane.doe@example.com",
      "contact_id":{ 
        "type": "orcid",
        "identifier": "https://orcid.org/0000-0000-0000-000X"
      }
    },
    "dmp_id": {
      "identifier": "https://example.com/data_management_plans/u9345ht9h35",
      "type": "url"
    },
    "project": [
      {
        "title": "Example Research Project"
      }
    ],
    "dataset": [
      {
        "title": "Recordings of the great horned owl"
      }
    ]
  }
}
```

The following is an example of a complete DMP ID metadata record:
```
{
  "dmp": {
    "title": "Example Research Project",
    "description": "Lorem ipsum ...",
    "language": "eng",
    "modified": "2022-01-28T17:52:14+00:00",
    "created":"2021-11-08T19:06:04+00:00",
    "contact": {
      "name": "Doe PhD., Jane A.",
      "dmproadmap_affiliation": {
        "name": "California Digital Library (cdlib.org)",
        "affiliation_id": {
          "type": "ror",
          "identifier": "https://ror.org/03yrm5c26"
        }
      },
      "mbox": "jane.doe@example.com",
      "contact_id":{ 
        "type": "orcid",
        "identifier": "https://orcid.org/0000-0000-0000-000X"
      }
    },
    "contributor": [
      {
        "name": "Smith, John",
        "role": ["http://credit.niso.org/contributor-roles/investigation"],
        "dmproadmap_affiliation": {
          "name": "California Digital Library (cdlib.org)",
          "affiliation_id": {
            "type": "ror",
            "identifier": "https://ror.org/03yrm5c26"
          }
        },
        "contributor_id":{ 
          "type": "orcid",
          "identifier": "https://orcid.org/0000-0000-0000-000Z"
        }
      }
    ],
    "dmp_id": {
      "identifier": "https://doi.org/10.12345/ABC123",
      "type": "file"
    },
    "dmproadmap_related_identifiers": [
      {
        "work_type": "output_management_plan",
        "descriptor": "is_metadata_for",
        "type": "url",
        "identifier": "https://api.dmphubdev.cdlib.org/dmps/doi.org/10.12345/ABC123/narrative" 
      },
      {
        "work_type": "software",
        "descriptor": "references",
        "type": "url",
        "identifier": "https://github.com/CDLUC3/dmp-hub-cfn" 
      }
    ],
    "dmproadmap_research_facilities": [
      {
        "name": "Organic and Analytical Chemistry Laboratory",
        "type": "laboratory",
        "facility_id": {
          "type": "ror",
          "identifier": "https://ror.org/04e8pda19"
        }
      }
    ],
    "ethical_issues_description": "The research output may contain PII that will need to be anonymized",
    "ethical_issues_exist": "yes",
    "ethical_issues_report": "https://example.com/privacy_policies.html",
    "project": [
      {
        "title": "Example Research Project",
        "description": "Lorem ipsum ...",
        "start": "2015-05-12",
        "end": "2024-11-29",
        "funding": [
          {
            "name": "National Institutes of Health (nih.gov)",
            "funder_id": {
              "type": "crossref",
              "identifier": "https://api.crossref.org/funders/100000002"
            },
            "dmproadmap_opportunity_number": "ABC123",
            "dmproadmap_project_number": "zyx987",
            "funding_status": "granted",
            "grant_id": {
              "type": "other",
              "identifier": "u3h93h35t435t"
            },
            "dmproadmap_funded_affiliations": [
              {
                "name": "California Digital Library (cdlib.org)",
                "affiliation_id": {
                  "type": "ror",
                  "identifier": "https://ror.org/03yrm5c26"
                }
              }
            ]
          }
        ]
      }
    ],
    "cost": [
      {
        "title": "Annual Preservation",
        "currency_code": "usd",
        "description": "The annual cost to preserve the datasets ...",
        "value": 242
      }
    ],
    "dataset": [
      {
        "title": "Recordings of the great horned owl",
        "type": "dataset",
        "description": "We will collect recordings of the great horned owl in the ...",
        "personal_data": "yes",
        "sensitive_data": "no",
        "data_quality_assurance": [
          "We will use standard naming conventions for the datasets and audio recordings"
        ],
        "dataset_id": {
          "identifier": "99999999",
          "type": "other"
        },
        "distribution": [
          {
            "title": "Distribution to Dryad",
            "data_access": "open",
            "description": "The primary distribution of the dataset ...",
            "byte_size": 23567456,
            "available_until": "2034-12-31",
            "host": {
              "title": "Dryad",
              "description": "Dryad is a great repository ...",
              "url": "https://datadryad.org",
              "dmproadmap_host_id": {
                "type": "url",
                "identifier": "https://www.re3data.org/api/v1/repository/555555555555"
              }
            },
            "license": [
              {
                "license_ref": "https://creativecommons.org/licenses/by/4.0/",
                "start_date": "2023-12-31"
              }
            ]
          }
        ],
        "issued": "2024-12-31",
        "keyword": [
          "biology"
        ],
        "metadata": [
          {
            "description": "Dublin Core",
            "language": "eng",
            "metadata_standard_id": {
              "identifier": "https://doi.org/10.25504/FAIRsharing.3nx7t",
              "type": "doi"
            }
          }
        ],
        "preservation_statement": "The outputs will be shared on the Dryad repository, a professionally managed data repository ...",
        "security_and_privacy": [
          {
            "title": "Oversight of Data Management and Sharing",
            "description": "My research assistant, will be responsible by anonymizing and archiving the data ..."
          }
        ],
        "technical_resource": [
          {
            "name": "Telescope",
            "description": "Open source web application that tracks progress of jobs submitted to remote servers ...",
            "dmproadmap_technical_resource_id": {
              "identifier": "https://scicrunch.org/resolver/RRID:SCR_017626",
              "type": "rrid",
            }
          }
        ]
      }
    ],
    "dmphub_versions": [
      { 
        "timestamp": "2022-01-28T17:52:14+00:00", 
        "url": "https://api.dmphub-dev.cdlib.org/dmps/10.12345/ABCDEFG?version=2022-01-28T17:52:14+00:00"
      },
      { 
        "timestamp": "2022-11-13T08:33:10+00:00", 
        "url": "https://api.dmphub-dev.cdlib.org/dmps/10.12345/ABCDEFG?version=2022-11-13T08:33:10+00:00"
      },
      { 
        "timestamp": "2021-11-08T19:06:04+00:00", 
        "url": "https://api.dmphub-dev.cdlib.org/dmps/10.12345/ABCDEFG?version=2021-11-08T19:06:04+00:00"
      }
    ]
  }
}
```

[<- Top](#table-of-contents)

# Explanation of DMP JSON contents:

The following describes each of the DMP JSON attributes including links to the RDA Common Standard definition when the values of the attribute are limited to a specific set of values. It includes a description of items along with their data type and whether or not they are **required** or **immutable**. In this case, **immutable** means that the DMPHub manages this information internally and should not be editable within the UI.

In cases where we note that a parent object (e.g. `contributor`) is not required, but some of its children are (e.g. `name` and `role`), we are specifying that those child elements are required IF there is an entry at all (e.g. `contributor` is not required, but if you include one you must supply the `name` and `role`).

- **title**: _String **required**_ - The title of the DMP (often the same as the project title)
- **description**: _String_ - A description of the DMP (often the same as the project decription)
- **created**: _Datetime (UTC) **immutable**_ - When the DMP was added to the DMPHub system (also the point when the DMP ID was registered).
- **modified**: _Datetime (UTC) **immutable**_ - When the DMP was last modified. This corresponds to the DMP version.
- **ethical_issues_exist**: _String (valid values: [yes, no, unknown])_ - Whether or not the project will deal with sensitive data or other ethical concerns
- **ethical_issues_description**: _String (only applicable if ethical_issues_exist is 'yes')_ - A summary of the concerns.
- **ethical_issues_report**: _URL (only applicable if ethical_issues_exist is 'yes')_ - A link to a policy document or website page
- **language**: _String **required** (default is 'eng') (valid values in [RDA common standard](https://github.com/RDA-DMP-Common/RDA-DMP-Common-Standard/blob/6de5ed2a490c16816ad49e0ca1386c6c5430eab9/examples/JSON/JSON-schema/1.1/maDMP-schema-1.1.json#L561)) - The language of the DMP
---
- **dmp_id**: _**immutable**_ - The DMP ID is assigned by the DMPHub API
  - **type**: _String_ - The type of identifier. This is always 'doi' for the DMPHub
  - **identifier**: _String (a DOI URL)_ The unique identifier for the DMP. It should be used when interacting with the DMPHub API
---
- **contact**: _**required** for new records and **immutable** otherwise_ - The creator/owner of the DMP. In the case of the Upload form, this should default to the currently logged in user
  - **name**: _String **required**_ - The full name of the contact 'Last, First'
  - **mbox**: _Email **required**_ - The email address
  - **dmproadmap_affiliation**: _**required**_ - The user's institution/organization
    - **name**: _String **required**_ - The name of the institution/organization (preferably from the ROR record)
    - **affiliation_id**: _**required**_
      - **type**: _String **required**_ - The type of identifier. This should always be 'ror'
      - **identifier**: _ROR URL **required**_ - The unique ROR id (e.g. https://ror.org/1234567890)
  - **contact_id**: _**required**_ 
    - **type**: _String **required**_ - The type of identifier. This should always be 'orcid'
    - **identifier**: _ORCID URL **required**_ - The unique ORCID id (e.g. https://orcid.org/0000-0000-0000-000X)
---
- **contributor**: _Array 0..n_ - An array of project contributors
  - **name**: _String **required**_ - The full name of the contact 'Last, First'
  - **mbox**: _Email_ - The email address
  - **role**: _[String] URL **at least 1 required** (valid values: [Credit Niso contributor roles](http://credit.niso.org/contributor-roles))_ - An array of contributor roles (e.g. `http://credit.niso.org/contributor-roles/investigation`)
  - **dmproadmap_affiliation**
    - **name**: _String **required**_ - Example University (example.edu)
    - **affiliation_id**:
      - **type**: _String **required**_ - The type of identifier. This should always be 'ror'
      - **identifier**: _ROR URL **required**_ - The unique ROR id (e.g. https://ror.org/1234567890)
  - **contributor_id**: 
    - **type**: _String **required**_ - The type of identifier. This should always be 'orcid'
    - **identifier**: _ORCID URL **required**_ - The unique ORCID id (e.g. https://orcid.org/0000-0000-0000-000X)
---  
- **dataset**: _Array 0..n_ - An array of anticipated project outputs (e.g. software, datasets, images, etc.).  
  - **type**: _String **required** (valid values: [audiovisual, collection, data_paper, dataset, event, image, interactive_resource, model_representation, physical_object, service, software, sound, text, workflow, other])_ - The type of project output
  - **title**: _String **required**_ - A name for the project output
  - **description**: _String_ - A description of the project output
  - **issued**: _Date (YYY-MM-DD format)_ - The anticipated release data for the project output
  - **keyword**: _[String]_ - An array of keywords applicable to the project output
  - **dataset_id**: - A unique identifier for the project output. Since these are anticipated objects and not yet real, this is often blank.
    - **type**: _String **required** (valid values in [RDA Common Standard](https://github.com/RDA-DMP-Common/RDA-DMP-Common-Standard/blob/6de5ed2a490c16816ad49e0ca1386c6c5430eab9/examples/JSON/JSON-schema/1.1/maDMP-schema-1.1.json#L248))_ - The type of identifier
    - **identifier**: _String **required**_ - The value of the identifier
  - **language**: _String **required** (default is 'eng') (valid values in [RDA common standard](https://github.com/RDA-DMP-Common/RDA-DMP-Common-Standard/blob/6de5ed2a490c16816ad49e0ca1386c6c5430eab9/examples/JSON/JSON-schema/1.1/maDMP-schema-1.1.json#L561)) - The language of the project output
  - **personal_data**: _String **required** (valid values: [yes, no, unknown])_ - Whether or not the project output will contain PII
  - **data_quality_assurance**: _[String]_ - An array of quality assurance statements about the project output
  - **preservation_statement**: _String_ - A preservation statement about the project output
  - **sensitive_data**: _String **required** (valid values: [yes, no, unknown])_ - Whether or not the project output will contain other sensitive info
  - **security_and_privacy**: _Array 0..n_ - Statements about security and privacy
    - **title**: _String **required**_ - A title for the security and privacy statement
    - **description**: _String **required**_ - The security and privacy statement
  - **metadata**: - An array 0..n of metadata standards that the project output will follow
    - **description**: _String_ - A description/name of the metadata standard
    - **metadata_standard_id**: 
      - **type**: _String **required** (valid values in [RDA Common Standard](https://github.com/RDA-DMP-Common/RDA-DMP-Common-Standard/blob/6de5ed2a490c16816ad49e0ca1386c6c5430eab9/examples/JSON/JSON-schema/1.1/maDMP-schema-1.1.json#L628))_ - The type of identifier
      - **identifier**: _String **required**_ - The value of the identifier
  - **technical_resource**: _Array 0..n_ - Technical resources used to produce the project output (e.g. an electron microscope)
    - **name**: _String **required**_ - The name of the resource
    - **description**: _String_ - A description of the resource
    - **dmproadmap_technical_resource_id**: 
      - **type**: _String **required** (valid values: [doi, url, other]) - The type of identifier
      - **identifier**: _String **required**_ - The value of the identifier
  - **distribution**: _Array 0..n_ - An array of repositories where the project output will be distributed to (e.g. GitHub, Dryad, Zenodo, etc.)
    - **title**: _String **required**_ - A title for the distribution
    - **byte_size**: _Number_ - The estimated size of the project output in bytes
    - **data_access**: _String **required** (valid values in [RDA Common Standard](https://github.com/RDA-DMP-Common/RDA-DMP-Common-Standard/blob/6de5ed2a490c16816ad49e0ca1386c6c5430eab9/examples/JSON/JSON-schema/1.1/maDMP-schema-1.1.json#L307))_ - The initial access level for the project output  
    - **host**: - The repository where the project output will be hosted
      - **title**: _String **required**_ The title of the host
      - **url**: _URL_ - The URL landing page for the host
      - **dmproadmap_host_id**: 
        - **type**: _String **required** ('url')_ - The type of identifier
        - **identifier**: _String **required** (valid values in [Re3Data database](https://www.re3data.org))_ - The value of the identifier
      - **license**: _Array 0..n_ - An array of license types along with their start dates. If there is only one, the start_date should match the project output's issue date
        - **license_ref**: _URL **required** (valid values in [SPDX database](https://spdx.org/licenses/))_ - the URL to the license 
        - **start_date**: _Date (YYY-MM-DD format)_ - The anticipated release data for the project output
---    
- **project**: _Array 1..n **required**_
  - **title**: _String **required**_ - The title of the research project
  - **description**: _String_ - The research project abstract
  - **start**: _Date (YYYY-MM-DD)_ - When the research project will begin.
  - **end**: _Date (YYYY-MM-DD)_ - When the research project will end.
  - **funding**: _Array 0..n_
    - **name**: _String **required**_ The name of the funding organization/institution
    - **funder_id**: 
      - **type**: _String **required** (valid values: [ror, fundref])_ - The type of identifier
      - **identifier**: _String **required** (the value from the [ROR database](https://ror.org))_ - The value of the identifier
    - **funding_status**: _String **required** (valid values: [planned, applied, granted, rejected])_ - The status of the funding application
    - **grant_id**: 
      - **type**: _String **required** (valid values: [doi, url, other])_ - The type of identifier
      - **identifier**: _String **required**_ - The value of the identifier
    - **dmproadmap_funded_affiliations**: _Array 0..n_
      - **name**: _String **required**_ The name of the institution/organization that received the funding
      - **affiliation_id**:
        - **type**: _String **required** (valid values: [ror])_ - The type of identifier
        - **identifier**: _String **required** (the value from the [ROR database](https://ror.org))_ - The value of the identifier
---
- **dmproadmap_sponsors**: _Array 0..n_
  - **name**: _String **required**_ - The name of the organization/institution that sponsored the research or where the research was performed (e.g. a research field station, laboratory, etc.). If there are no sponsors defined here, then it is assumed that the research took place at the contributor's affiliations. 
  - **affiliation_id**:
    - **type**: _String **required** (valid values: [ror, doi, url])_ - The type of identifier
    - **identifier**: _String **required**_ - The value of the identifier
---
- **dmproadmap_related_identifiers**: _Array 0..n_
  - **descriptor**: _String **required** (valid values found in the 'relationType' definition in the [DataCite Metadata Schema](https://schema.datacite.org/meta/kernel-4.4/)_- Values should be lower case and use an `_` to separate words (e.g. The DataCite value `isReferencedBy` should be `is_referenced_by`)
  - **type**: _String **required** (valid values found in the 'relatedIdentifierType' definition in the [DataCite Metadata Schema](https://schema.datacite.org/meta/kernel-4.4/)_ - Values should be in lower case (e.g. The DataCite value `ISSN` should be `issn`)
  - **identifier**: _String **required**_ - The value of the identifier
  - **work_type**: _String **required** (valid values are: [article, dataset, preprint, software, supplemental_information, paper, book, protocol])_ - The type of object the identifier points to
---
- **dmphub_versions**: _Array 1..n_ - The list of versions for the DMP. Sorted by timestamp descending. The top entry is always the latest version. There will always be an entry for the latest version even if there are no historical versions.
  - **timestamp**: _DateTime (UTC) **required**_ - The date and time the version was created. These timestamps are ALWAYS equal to the DMP `modified` timestamp.
  - **url**: _URL **required**_ - A link to fetch the version from the DMPHub API
```

[<- Top](#table-of-contents)