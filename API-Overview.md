[<- Home](home)

You can visit our [OpenAPI specification](https://dmphub-dev.cdlib.org/api-docs#/) page to explore the API functionality.

## Authorization

The API supports the OAuth2 `client_credentials` grant flow. You need to call the `oauth2/token` endpoint. Like this:
```
curl -v -H 'Authorization: Basic BASE64(client_id:client_secret)' / 
        -H 'Content-Type: application/x-www-form-urlencoded' /
        -d 'grant_type=client_credentials&scope=https://auth.example.com/dev.read https://auth.example.com/dev.write' /
   https://auth.example.com/oauth2/token
```
Where `BASE64(client_id:client_secret)` is your client_id and client_secret separated by a colon and encoded as Base64. Here is an example of how to do that in ruby:
```
encoded = Base64.strict_encode64("#{client_id}:#{client_secret}")
```

Available Scopes:
- `https://auth.example.com/dev.read`
- `https://auth.example.com/dev.write`
- `https://auth.example.com/dev.delete`

Once you have a valid access_token, you will need to supply it in the Authorization header. For example: `Authorization: [token]`

## Standard Headers

Aside from the `Authorization` header required by any endpoint that requires a Scope, you should also include and 'Accept' header and a 'Content-Type' header. The values for both are always `application/json` unless otherwise noted.

## Response structures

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

## Error Codes


## Pagination

The standard response includes information to help you traverse the possible results from the endpoint. 
- `total_items` provides you with the number of potential records available from the endpoint.
- `page` the current page you are on
- `per_page` the number of items included on the page
- `first` a link to the first page (assuming there are more than 1 page)
- `last` a link to the last page (assuming there are more than 1 page)
- `prev` a link to the prior page (assuming there are more than 1 page and you are not on the 1st page)
- `next` a link to the next page (assuming there are more than 1 page and you are not on the last page)

For endpoints that allow it, you can specify the total number of items `per_page` you would like to receive (default: 25, maximum: 250) and which `page` (default: 1) you would like to receive. For example: `endpoint?page=3&per_page=100`

## Available endpoints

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

- Required Scope: `https://auth.example.com/dev.write`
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

- Required Scope: `https://auth.example.com/dev.write`
- Path Param(s): `dmp_id` is the DMP's DMP ID without it's protocol (e.g. `10.12345/ABC123` or `doi.org/10.12345/ABC123`) 
- Body: The should contain the DMP ID metadata see [the DMP ID examples](#full-dmp-metadata) below for an example.
- Successful Response Code: 200

A successful response will include the full DMP ID metadata. The `dmphub_versions` array will contain the links to all prior versions.

See [the DMP ID examples](#full-dmp-metadata) below for an example response.

### DELETE api.dmphub-dev.cdlib.org/dmps/{dmp_id}
Scope: 'https://auth.example.com/dev.delete'

## Forthcoming endpoints

### GET api.dmphub-dev.cdlib.org/funders?search=name

Allows you to search the list of available funder organizations. 

- Required Scope: `https://auth.example.com/dev.write`
- Query Param(s): `search` expects the name, acronym, or domain of the funder (e.g. 'National Institutes of Health', 'NIH' or 'nih.gov')
- Successful Response Code: 200

Example of the `items` array for a successful response:
```
[
  {
    "name": "National Institutes of Health (nih.gov)",
    "funder_id": {
"identifier": "https://api.crossref.org/funders/100000002",
"type": "fundref"
    },
    "funder_api": "api.dmphub-dev.cdlib.org/funders/100000002/api",
    "funder_api_label": "Project lookup",
    "funder_api_guidance": "Please enter your research project title"
  },
  {
    "name": "National Science Foundation (nsf.gov)",
    "funder_id": {
"identifier": "[https://api.crossref.org/funders/10000001](https://api.crossref.org/funders/100000001)",
"type": "fundref"
    }
  }
]
```

Note the first example contains `funder_api` fields. The presence of these fields indicates that you can query the funder to help find a research project proposal. This can aid in the automated population of DMP metadata.

### GET api.dmphub-dev.cdlib.org/orgs?search=name

Allows you to search the list of available organizations and institutions. 

- Required Scope: `https://auth.example.com/dev.write`
- Query Param(s): `search` expects the name, acronym, or domain of the funder (e.g. 'California Digital Library', 'CDL' or 'cdlib.org')
- Successful Response Code: 200

Example of the `items` array for a successful response:
```
[
  {
    "name": "California Digital Library (cdlib.org)",
    "affiliation_id": {
"identifier": "https://ror.org/03yrm5c26",
"type": "ror"
    }
  }
]
```

### GET api.dmphub-dev.cdlib.org/repositories?search=blah

Allows you to search the list of available research output repositories. 

- Required Scope: `https://auth.example.com/dev.write`
- Query Param(s): `search` expects the name or domain of the repository (e.g. 'Dryad' or 'data dryad.org')
- Successful Response Code: 200

Example of the `items` array for a successful response:
```
[
  {
    "title": "Dryad",
    "description": "Dryad is an international repository of data …",
    "url": "https://datadryad.org",
    "dmproadmap_host_id": {
      "identifier": "https://www.re3data.org/repository/r3d100000044",
      "type": "url"
    }
  }
]
```

### GET api.dmphub-dev.cdlib.org/contributor_roles

Allows you to search the list of available contributor roles. 

- Required Scope: `https://auth.example.com/dev.write`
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

### GET api.dmphub-dev.cdlib.org/funders/{funder_id}/api?search=blah

- Required Scope: `https://auth.example.com/dev.write`
- Path Param(s): `funder_id` should match the Crossref funder id returned by a result from `api.dmphub-dev.cdlib.org/funders`
- Query Param(s): The `search` param should contain the value that the API is looking for. This is typically the title of the research project or the award number, but check the response from `api.dmphub-dev.cdlib.org/funders` for guidance.
- Successful Response Code: 200

The ‘funder_id’ in the path should match the Crossref funder id value for the funder record For example: `10000002`. 

Note that this endpoint is intended to be used in conjunction with the `GET api.dmphub-dev.cdlib.org/funders?search=name` endpoint which will return the call for this endpoint. See it's documentation for more details. 

If the designated 'funder_id' does not support an API, then this call will return an HTTP 501 'Not Implemented'.

- Required Scope: `https://auth.example.com/dev.write`
- Path Param(s): `funder_id` should match the Crossref funder id returned by a result from `api.dmphub-dev.cdlib.org/funders`
- Query Param(s): The `search` param should contain the value that the API is looking for. This is typically the title of the research project or the award number, but check the response from `api.dmphub-dev.cdlib.org/funders` for guidance.
- Successful Response Code: 200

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
    "contributor": [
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

### GET /dmps/{dmp_id}/narrative

Retrieves the DMP narrative document for download. 

- Required Scope: N/A - this endpoint is publicly accessible
- Path Param(s): `dmp_id` the DMP ID you are uploading the document for. Do not include the protocol (e.g. `doi.org/10.12345/ABC123`)
- Header(s): You should specify `Accept: application/pdf`
- Successful Response Code: 200

Note that this endpoint will return an HTTP 403 if the document does not exist. 

You can tell if a DMP ID has a narrative document by the presence of the `dmproadmap_related_identifiers` array with an entry for `"descriptor": "is_metadata_for"` and `"work_type": "output_management_plan"`. That entry will contain the URL for this endpoint.

### DMP Narrative Document Submission: PUT api.dmphub-dev.cdlib.org/dmps/{dmp_id}/narrative

Uploads a DMP narrative document (preferably as PDF). 

- Required Scope: `https://auth.example.com/dev.write`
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


## Full DMP metadata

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
        "url": "https://example.com/api/v0/dmps/10.12345/ABCDEFG?version=2022-01-28T17:52:14+00:00"
      },
      { 
        "timestamp": "2022-11-13T08:33:10+00:00", 
        "url": "https://example.com/api/v0/dmps/10.12345/ABCDEFG?version=2022-11-13T08:33:10+00:00"
      },
      { 
        "timestamp": "2021-11-08T19:06:04+00:00", 
        "url": "https://example.com/api/v0/dmps/10.12345/ABCDEFG?version=2021-11-08T19:06:04+00:00"
      }
    ]
  }
}
```



You can use the `POST api.dmphub-dev.cdlib.org/dmps/validate` during development to validate that your intended JSON payload for this call is valid. The response will contain detailed error information. 

A successful response will include an HTTP 201 and the DMP metadata you passed in. The ‘dmp_id’ field will now contain the registered DMP ID. (Note that the rest of the metadata is excluded here for brevity)
{
  "dmp": {
    "dmp_id": {
"identifier": "https://doi.org/10.12345/ABC123",
"type": "doi"
    }
  }
}

Fetch currently signed in user info: GET api.dmphub-dev.cdlib.org/me
Only ever returns the currently signed in user’s information. This will be ‘canned’ during the development phase meaning it will always return Jane Doe’s record)
{
  "name": "Doe, Jane",
  "mbox": "[jane.doe@example.com](mailto:jane.doe@example.com)",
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
Funder search: GET api.dmphub-dev.cdlib.org/funders?search=name
The search query parameter can accept name and or acronym searches (e.g. Massachusetts Institute of Technology or MIT)
[
  {
    "name": "National Institutes of Health (nih.gov)",
    "funder_id": {
"identifier": "https://api.crossref.org/funders/100000002",
"type": "fundref"
    },
    "funder_api": "api.dmphub-dev.cdlib.org/funders/100000002/api",
    "funder_api_label": "Project lookup",
    "funder_api_guidance": "Please enter your research project title"
  },
  {
    "name": "National Science Foundation (nsf.gov)",
    "funder_id": {
"identifier": "[https://api.crossref.org/funders/10000001](https://api.crossref.org/funders/100000001)",
"type": "fundref"
    }
  }
]

Affiliation search: GET api.dmphub-dev.cdlib.org/orgs?search=name
The search query parameter can accept name and or acronym searches (e.g. Massachusetts Institute of Technology or MIT)
[
  {
    "name": "California Digital Library (cdlib.org)",
    "affiliation_id": {
"identifier": "https://ror.org/03yrm5c26",
"type": "ror"
    }
  }
]
Repository search: GET api.dmphub-dev.cdlib.org/repositories?search=blah
The search query parameter can accept the name of the repository
[
  {
    "title": "Dryad",
    "description": "Dryad is an international repository of data …",
    "url": "https://datadryad.org",
    "dmproadmap_host_id": {
      "identifier": "https://www.re3data.org/repository/r3d100000044",
      "type": "url"
    }
  }
]
Contributor roles: GET api.dmphub-dev.cdlib.org/contributor_roles
The available contributor role options can be obtained by calling this endpoint. Note the default will contain a ‘default’ entry and each one contains a ‘label’ to display to the user.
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
Funder API search: GET api.dmphub-dev.cdlib.org/funders/{funder_id}/api
The ‘funder_id’ in the path should match the crossref value for the funder record (see results of the funder search above. For example ‘10000002’). Results from funder APIs (we will only start with National Institutes of Health (NIH) record initially, additional ones added later will supply the same standardized response):
[
  {
    "title": "Example Research Project",
    "description": "Lorem ipsum ...",
    "dmproadmap_opportunity_number": "ABC123",
    "dmproadmap_project_number": "zyx987",
    "start": "2023-09-13",
    "end": "2026-01-01",
    "grant_id": {
      "identifier": "u3h93h35t435t",
      "type": "other"
    },
    "contributor": [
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

Form submission: POST api.dmphub-dev.cdlib.org/dmps/narrative
The file upload portion of the form submission. Do this as step 1. Use this endpoint to upload the PDF file. The value in the response should be used as the ‘dmp_id’ in the final forma submission (see the ‘POST api.dmphub-dev.cdlib.org/dmps’ api spec)

A successful response will contain an HTTP 201 and a temporary identifier for the DMP. This identifier will be used to connect the uploaded PDF to the subsequent form submission.
{
  "dmp_id": {
    "identifier": "dmps/3824g4g24g.pdf",
    "type": "file"
  }
}
Form submission: POST api.dmphub-dev.cdlib.org/dmps
The form submission should look like the following example. You can refer to the [API documentation](https://github.com/CDLUC3/dmp-hub-cfn/wiki/API-Overview) for a detailed explanation of each field. Note that the ‘dmp_id’ here should be the one returned by the PDF file upload mentioned above. 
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
      "identifier": "dmps/3824g4g24g.pdf",
      "type": "file"
    },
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
            }
          }
        ]
      }
    ],
    "dataset": [
      {
        "title": "Generic dataset",
        "type": "dataset",
        "personal_data": "yes",
        "sensitive_data": "no",
        "distribution": [
          {
            "title": "Distribution to Dryad",
            "data_access": "open",
            "host": {
              "title": "Dryad",
              "description": "Dryad is a great repository ...",
              "url": "https://datadryad.org",
              "dmproadmap_host_id": {
                "type": "url",
                "identifier": "https://www.re3data.org/api/v1/repository/555555555555"
              }
            }
          }
        ]
      }
    ],
    "dmphub_versions": [
      { 
        "timestamp": "2022-01-28T17:52:14+00:00", 
        "url": "https://example.com/api/v0/dmps/10.12345/ABCDEFG?version=2022-01-28T17:52:14+00:00"
      },
      { 
        "timestamp": "2022-11-13T08:33:10+00:00", 
        "url": "https://example.com/api/v0/dmps/10.12345/ABCDEFG?version=2022-11-13T08:33:10+00:00"
      },
      { 
        "timestamp": "2021-11-08T19:06:04+00:00", 
        "url": "https://example.com/api/v0/dmps/10.12345/ABCDEFG?version=2021-11-08T19:06:04+00:00"
      }
    ]
  }
}




***********************************************************************

```
{
  "status":200,
  "requested":"/dmps/10.12345/ABC123",
  "requested_at":"2023-02-08T18:49:45621UTC",
  "total_items":1,
  "page":1,
  "per_page":25,
  "items": [
    {
      "dmp": {
        "contact": {
          "name": "Jane Doe",
          "affiliation": {
            "name": "Example Research Institute (example.com)",
            "affiliation_id": {
              "type": "ror",
              "identifier": "https://ror.org/AAAAAAAA"
            }
          },
          "mbox": "jane.doe@example.com",
          "contact_id":{ 
            "type": "orcid",
            "identifier": "https://orcid.org/0000-0000-0000-0ABC"
          }
        },
        "contributor": [
          {
            "name": "Phil Specter",
            "role": ["http://credit.niso.org/contributor-roles/investigation"],
            "affiliation": {
              "name": "Example Research Institute (example.com)",
              "affiliation_id": {
                "type": "ror",
                "identifier": "https://ror.org/AAAAAAAA"
              }
            },
            "mbox": "phil.specter@example.com",
            "contributor_id":{ 
              "type": "orcid",
              "identifier": "https://orcid.org/0000-0000-0000-000Z"
            }
          },
          {
            "name": "Brian Wilson",
            "role": ["http://credit.niso.org/contributor-roles/data-curation",
                     "http://credit.niso.org/contributor-roles/investigation"],
            "affiliation": {
              "name": "Example University (example.edu)",
              "affiliation_id": { 
                "type": "ror",
                "identifier": "https://ror.org/BBBBBBBB"
              }
            },
            "contributor_id":{ 
              "type": "orcid",
              "identifier": "https://orcid.org/0000-0000-0000-000Y"
            }
          }
        ],
        "project": [
          {
            "start": "2015-05-12",
            "description": "<p>11th studio album by the American rock band the Beach Boys, released on May 16, 1966.</p>",
            "end": "2024-11-29",
            "funding": [
              {
                "name": "Capital Records (example.gov)",
                "funder_id": {
                  "type": "ror",
                  "identifier": "https://ror.org/CCCCCCCC"
                },
                "dmproadmap_funded_affiliations": [
                  {
                    "name": "Example University (example.edu)",
                    "affiliation_id": { 
                      "type": "ror",
                      "identifier": "https://ror.org/BBBBBBBB"
                    }
                  }
                ],
                "funding_status": "granted"
              }
            ],
            "dmproadmap_opportunity_number": "Award-123",
            "dmproadmap_project_number": "prj-XYZ987-UCB",
            "title": "Pet Sounds"
          }
        ],
        "language": "eng",
        "modified": "2022-11-14T22:18:18Z",
        "dmproadmap_external_system_identifier": "https://doi.org/10.48321/D1CW23",
        "created":"2021-11-08T19:06:04Z",
        "dmproadmap_related_identifiers": [
          {
            "work_type": "dataset",
            "identifier": "https://doi.org/10.12345/ZYXWVUT",
            "descriptor": "references",
            "type": "doi"
          },
          {
            "work_type": "article",
            "identifier":"https://doi.org/10.12345/ABCDEFG",
            "descriptor": "cites",
            "type": "doi"
          }
        ],
        "dmp_id": {
          "type": "doi",
          "identifier": "https://doi.org/10.98765/99999991"
        },
        "ethical_issues_exist": "yes",
        "ethical_issues_description":"The recordings may contain some PII. See the report for details.",
        "ethical_issues_report": "https://example.edu/projects/123/pii.html",
        "dataset": [
          {
            "metadata": [
              {
                "metadata_standard_id": {
                  "type": "url",
                  "identifier": "https://rdamsc.bath.ac.uk/api2/m9"
                },
                "description": "Darwin Core - <p>A body of standards, including a glossary of terms</p>"
              }
            ],
            "dataset_id": { 
              "type": "other",
              "identifier": "1550"
            },
            "description":"<p>'God Only Knows' is often praised as one of the greatest songs ever written.</p>",
            "distribution": [
              {
                "host": {
                  "description": "<p>Capital Records is an American record label distributed by Universal Music Group.</p>",
                  "dmproadmap_host_id": {
                    "type": "url",
                    "identifier": "https://www.re3data.org/api/v1/repository/555555555555"
                  },
                  "title": "Capital Records, LLC",
                  "url": "https://www.capitolrecords.com"
                },
                "license": [
                  {
                    "license_ref": "https://spdx.org/licenses/CC-BY-4.0.json",
                    "start_date": "2021-05-18T00:00:00Z"
                  }
                ],
                "data_access": "open",
                "title": "God Only Knows"
              }
            ],
            "technical_resource":[],
            "title": "Initial demo recording for 'God Only Knows' track",
            "type": "dataset",
            "personal_data": "unknown",
            "sensitive_data": "unknown",
            "preservation_statement": "",
            "issued": "2021-05-18T00:00:00Z",
            "keyword": ["Music"],
            "data_quality_assurance": [""]
          }
        ],
        "description": "<p>Pet Sounds refined the themes and complex arranging style Wilson had introduced with The Beach Boys Today!.</p>",
        "title":"Initial demo tracks for Pet Sounds."
      }
    }
  ]
}
```

This endpoint will always return the latest version of the DMP unless you specify a specific historical version as a query string parameter (e.g. `/dmps/10.12345/ABC123?version=2022-12-20T11:00:13+00:00`).

Available versions can be found in the DMP's JSON in the `dmphub_versions` array. See the 'DMP JSON structure' section below for details. If the `dmphub_versions` array is not present then you can assume that there is only the one version of the DMP.

Any failures will include an appropriate HTTP response code and message (e.g. 404, 400, etc.)

### `POST [api-url]/dmps/`
Create a new DMP. This endpoint expects the DMP's metadata as a JSON object. A successful response with include an HTTP 201 status code along with the DMP's JSON (which will now include it's assigned `dmp_id`).

See the `dmp` object in the above JSON for an example of the JSON you should send.

Example of how to call this endpoint (example includes a minimal DMP JSON record):
```
curl -v -X POST -H 'Authorization: [token]' /
                -H 'Content-Type: application/json' /
                -d '{"dmp": {"title": "Example DMP","created": "2022-05-24T12:33:44Z","modified": "2022-05-24T12:33:44Z","contact": {"name": "jane doe","mbox": "jane@example.edu","contact_id": {"type": "orcid","identifier": "https://orcid.org/0000-0000-0000-000X"}},"dmp_id": {"type": "doi","identifier": "https://example.com/11111"},"dataset": [],"project": []}}' /
  https://api.example.com/dmps
```

Any failures will include an appropriate HTTP response code and message. Note that invalid JSON will always include detailed information about what parts of the JSON were invalid (e.g. empty 'title', invalid value for 'funding_status', etc.)

### `PUT [api-url]/dmps/{dmp_id+}`
Update an existing DMP. This endpoint expects the DMP's metadata as a JSON object. A successful response with include an HTTP 200 status code along with the DMP's JSON (which will now include an additional entry in the `dmp_versions` array).

Any failures will include an appropriate HTTP response code and message. Note that invalid JSON will always include detailed information about what parts of the JSON were invalid (e.g. empty 'title', invalid value for 'funding_status', etc.)

### `POST [api-url]/dmps/validate`
Validate a DMP's JSON. This endpoint expects the DMP's metadata as a JSON object. A successful response with include an HTTP 200 status code.

Any failures will include an appropriate HTTP response code and detailed information about what parts of the JSON were invalid (e.g. empty 'title', invalid value for 'funding_status', etc.)

### Forthcoming endpoints:
- `GET [api-url]/dmps/` - Returns the DMPs for the current user (we can allow search term and facets once they are defined)

## Testing API access for system-to-system integrations

Ensure that you can authenticate and receive back a valid JWT (the credentials can be found in the AWS console under the Cognito user pool's app integration section). You can find your Cognito URL in the AWS console by navigating to UserPool you want to authenticate against.
```
curl -vL -X POST \
  -H 'Accept: application/json' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'grant_type=client_credentials&client_id=[client_id]&client_secret=[client_secret]&scope=https://auth.example.com/api.read' \
  https://[cognito_url]/token

```

Then verify that you can access the API endpoints (not the :domain can be found in the AWS console under the Api Gatway's stack)
```
curl -v -H 'Accept: application/json' \
        -H 'Authorization: [token]'
        https://api.example.com/v0/dmps
```

## DMP JSON structure

The DMP JSON format this system uses is based on the [RDA Common Metadata Standard](https://github.com/RDA-DMP-Common/RDA-DMP-Common-Standard) to describe DMP metadata.

The following is an example of a DMP JSON object that would be returned by the API. Note that this represents a fetch for a single DMP record (e.g. `https://api.example.org/dmps/10.12345/ABCDEFG`). Endpoints that return multiple DMPs (e.g. `https://api.example.org/dmps?search=example&page=3`) will return a subset of the JSON object (e.g. title, contact, etc.) to reduce the size of the resultset.

See the 'Explanation of DMP JSON contents' below for an explanation of these fields.

```json
{
  "dmp": {
    "title": "Example DMP",
    "description": "An exceptional example of complete DMP metadata",
    "created": "2021-11-08T19:06:04+00:00",
    "modified": "2022-01-28T17:52:14+00:00",
    "ethical_issues_description": "We may need to anonymize user data",
    "ethical_issues_exist": "yes",
    "ethical_issues_report": "https://example.edu/privacy_policy",
    "dmp_id": {
      "type": "doi",
      "identifier": "https://doi.org/10.12345/ABCDEFG"
    },
    "contact": {
      "name": "Doe, Jane",
      "mbox": "jane.doe@example.edu",
      "dmproadmap_affiliation": {
        "name": "Example University (example.edu)",
        "affiliation_id": {
          "type": "ror",
          "identifier": "https://ror.org/1234567890"
        }
      },
      "contact_id": {
        "type": "orcid",
        "identifier": "https://orcid.org/0000-0000-0000-000X"
      }
    },
    "contributor": [
      {
        "name": "Doe, Jane",
        "mbox": "jane.doe@example.edu",
        "role": [
          "http://credit.niso.org/contributor-roles/data-curation",
          "http://credit.niso.org/contributor-roles/investigation"
        ],
        "dmproadmap_affiliation": {
          "name": "Example University (example.edu)",
          "affiliation_id": {
            "type": "ror",
            "identifier": "https://ror.org/1234567890"
          }
        },
        "contributor_id": {
          "type": "orcid",
          "identifier": "https://orcid.org/0000-0000-0000-000X"
        }
      }, {
        "name":"Smith PhD., Jennifer",
        "role": [
          "http://credit.niso.org/contributor-roles/investigation"
        ],
        "dmproadmap_affiliation": {
          "name": "University of Somewhere (somwhere.edu)",
          "affiliation_id": {
            "type": "ror",
            "identifier": "https://ror.org/0987654321"
          }
        }
      }, {
        "name": "James, Sarah R.",
        "role": [
          "http://credit.niso.org/contributor-roles/project_administration"
        ]
      }
    ],
    "dataset": [
      {
        "type": "dataset",
        "title": "Images of cats",
        "description": "Collection of cat images",
        "issued": "2022-03-15",
        "keyword": [
          "felis catus", 
          "animal psychology"
        ],
        "dataset_id": {
          "type": "other",
          "identifier": "12345"
        },
        "language": "eng",
        "metadata": [
          {
            "description": "A common metadata standard for datasets",
            "language": "eng",
            "metadata_standard_id": {
              "type": "url",
              "identifier": "https://example.com/metadata_standards/123"
            }
          }
        ],
        "personal_data": "no",
        "data_quality_assurance": [
          "We will ensure that the preserved copies are of high quality"
        ],
        "preservation_statement": "We are going to preserve this data for 20 years",
        "security_and_privacy": [
          {
            "title": "Data security",
            "description": "We're going to anonymize cat names in the metadata for these images."
          }
        ],
        "sensitive_data": "yes",
        "technical_resource": [
          {
            "name": "Image processing AI",
            "description": "An example of a technical resource",
            "dmproadmap_technical_resource_id": {
              "type": "url",
              "identifier": "https://rrids.example.org/98765"
            }
          }
        ],
        "distribution": [
          {
            "title": "Distribution of 'Cat images' to 'Random repo'",
            "access_url": "https://example.edu/datasets/00000",
            "download_url": "https://example.edu/datasets/00000.gzip",
            "available_until": "2052-03-15",
            "byte_size": 1234567890,
            "data_access": "shared",
            "format": [
              "application/vnd.ms-excel"
            ],
            "host": {
              "title": "Random repo",
              "url": "A generic data repository",
              "dmproadmap_host_id": {
                "type": "url",
                "identifier": "https://hosts.example.org/765675"
              }
            },
            "license": [
              {
                "license_ref": "https://licenses.example.org/zyxw",
                "start_date": "2022-03-15"
              }
            ]
          }
        ]
      }
    ],
    "language": "eng",
    "project": [
      {
        "title": "Example research project",
        "description": "Abstract of what we're going to do.",
        "start": "2015-05-12T00:00:00Z",
        "end": "2024-05-24T11:32:21-07:00",
        "funding": [
          {
            "name": "National Funding Organization",
            "funder_id": {
              "type": "fundref",
              "identifier": "http://dx.doi.org/10.13039/100005595"
            },
            "funding_status": "granted",
            "grant_id": {
              "type": "url",
              "identifier": "https://nfo.example.org/awards/098765"
            },
            "dmproadmap_funded_affiliations": [
              {
                "name": "Example University (example.edu)",
                "affiliation_id": {
                  "type": "ror",
                  "identifier": "https://ror.org/1234567890"
                }
              }
            ]
          }
        ]
      }
    ],
    "dmproadmap_sponsors": [
      {
        "name": "Example Photo Lab",
        "affiliation_id": {
          "type": "ror",
          "identifier": "https://ror.org/abcdefg"
        }
      }
    ],
    "dmproadmap_related_identifiers": [
      {
        "descriptor": "cites",
        "type": "doi",
        "identifier": "https://doi.org/10.21966/1.566666",
        "work_type": "dataset"
      },{
        "descriptor": "is_referenced_by",
        "type": "doi",
        "identifier": "10.1111/fog.12471",
        "work_type": "article"
      }
    ],
    "dmphub_versions": [
      { 
        "timestamp": "2022-01-28T17:52:14+00:00", 
        "url": "https://example.com/api/v0/dmps/10.12345/ABCDEFG?version=2022-01-28T17:52:14+00:00"
      },
      { 
        "timestamp": "2022-11-13T08:33:10+00:00", 
        "url": "https://example.com/api/v0/dmps/10.12345/ABCDEFG?version=2022-11-13T08:33:10+00:00"
      },
      { 
        "timestamp": "2021-11-08T19:06:04+00:00", 
        "url": "https://example.com/api/v0/dmps/10.12345/ABCDEFG?version=2021-11-08T19:06:04+00:00"
      }
    ]
  }
}
```

## Explanation of DMP JSON contents:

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
