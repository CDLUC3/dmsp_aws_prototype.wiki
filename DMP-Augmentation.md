## Overview

The DMP system maintains a list of Augmenters that run on a scheduled basis to harvest information about a DMP's related works and funding. The system relies on several DyanmoDB records. 

The first contains a list of registered augmenters (grouped into the types of information they harvest) and a record of prior runs. For example:
```JSON
{
  "PK": "AUGMENTERS",
  "SK": "LIST",
  "related_works": [
    { "PK": "AUGMENTERS#datacite" }
  ],
  "awards": [
    { "PK": "AUGMENTERS#nih" }
  ],
  "runs": [
    {
     "dmps_processed": 2,
     "end": "2023-11-09T00:00:34+00:00",
     "id": "2023-11-09_3ce99dc2612a60a2",
     "start": "2023-11-09T00:00:33+00:00"
    }
  ]
}
```

Each registered augmenter also has its own record that contains information about when it should be run, how it can be triggered, and when it was last run. For example:
```JSON
{
  "PK": "AUGMENTERS#datacite",
  "SK": "PROFILE",
  "frequency": "daily",
  "last_run": "2023-11-09T00:00:33+00:00",
  "name": "DataCite",
  "trigger": {
    "detail-type": "RelatedWorkScan",
    "resource": "event-bridge"
  }
}
```

## Scheduling
The `AugmentationScheduler` lambda function is kicked off by a scheduled EventBridge rule every evening. The function fetches the main `AUGMENTERS` record and then retrieves the individual augmenter records to determine if it should be run. For example an augmenter that has a frequency of 'weekly' will only be run once a week. 

The `AugmentationScheduler` queries the DynamoDB Table for DMP ID s that may have related_works or funding available in external systems. The criteria we use to determine if a DMP is ready is:
- The DMP's project end date is within the next year
- Or the DMP does not have a project end date specified but was registered over a year ago
- And the project end date or registration date are NOT more than 3 years ago

For each DMP found, the `AugmentationScheduler` publishes a message based on the individual augmenter's `trigger` that will kick off the augmenter's corresponding Lambda function. The individual Augmenters listen for either a `RelatedWorkScan` or an `AwardScan` message. For example:
```json
{
  "time": "2023-10-17T23:19:26Z",
  "source": "example.com:lambda:event_publisher",
  "detail_type": "RelatedWorkScan",
  "detail": {
    "run_id": "2023-10-17_b3a85409d2b49ebe",
    "augmenter": "AUGMENTERS#datacite",
    "dmp_pk": "DMP#doi.org/10.11111/22334455"
  },
  "event_bus_name": "arn:aws:events:us-west-2:MY_ACCOUNT:event-bus/my-eventbridge"
}
```

The `run_id` assigned by the `AugmentationScheduler` is passed on to each Augmenter which attaches that `run_id` to any related works or funding that it discovers. The `run_id` will also appear in the augmenter function's logs.

## Harvesting

Note: An Augmenter will only run if it is ready (e.g. its frequency is 'daily' and it was last run 28 hours ago).

Each Augmenter is responsible for fetching relevant information from an external system and then transforming the results into a standardized JSON format. This format contains all of the information needed to compare it to a DMP ID record to determine if it is a match. For example:
```JSON
{
  "title": "Example research project",
  "abstract": "Lorem ipsum psuedo abstract",
  "keywords": ["foo", "bar"],
  "people": [
    { 
      "id": "https://orcid.org/blah",
      "last_name": "doe",
      "affiliation": { "id": "https://ror.org/test", "name": "Test University" }
    }
  ],
  "fundings": [
    { "id": "https://doi.org/crossref123", "name": "Federal Funder", "grant": ["1234", "http://foo.bar/543"] }
  ],
  "repositories": [
    { "id": ["http://some.repo.org", "https://doi.org/re3data123"], "name": "Generic Repository" }
  ]
}
```

The standardized JSON is then passed to the 1Uc3DmpId::Comparator1 class along with a specific DMP ID record. The Comparator uses the information provided to weight and score each of the standardized JSON elements to determine how likely it is that the record is related to the DMP ID.

## Detecting related works and funding
The 1Comparator1 generates a score and a confidence rating along with any reasons/notes about how it came up with the score. Please note that this will continue to be refined during the pilot project,

The current 1Comparator1 scoring logic is:
- A confidence rating of `Absolute` (score: 100) means that we had either a match on the Grant id or the DMP ID itself. The possible reason notes are: `the grant ID matched` or `the DMP ID matched`

- A confidence rating of `High` (score: > 10) means that it is very likely that the work is related to the DMP ID 
- A confidence rating of `Medium` (score:  between 6 and 10) means that it is possible that the work is related but needs human review
- A confidence rating of `Low` (score:  between 3 and 5) means that it is unlikely to be related to the DMP ID but it has enough similarities that a human should verify

A confidence score of `High`, `Medium` or `Low` will always have some combination of the following reasons/notes (and * their relevant score values):
  - `the funding opportunity number matched` (score: 5)
  - contributor ORCIDs matched (score: 2 per ORCID)
  - contributor names and affiliations matched (score: 1 per contributor)
  - repositories matched (score: 1 per repository)
  - keywords matched (score: 1)
  - titles are similar (score: 5 or 2 depending on the NLP [WhiteSimilarity](https://www.rubydoc.info/gems/text/1.3.1/Text/WhiteSimilarity) score)
  - abstracts are similar (score: 5 or 2 depending on the NLP [WhiteSimilarity](https://www.rubydoc.info/gems/text/1.3.1/Text/WhiteSimilarity) score)

## Augmentation

If the `Comparator` determines that the related work or funding may be related to the DMP ID, it passes the work/funding to the `Uc3DmpId::Augmenter` for processing.

The `Augmenter` first checks to determine if it has already been notified of the related work/funder OR if the information is already a part of the DMP ID record.

Assuming that the related work/funding has not been seen before, the `Augmenter` adds (or updates) an Augmentation DynamoDB record for the DMP ID. For example:
```JSON
{
  "PK": "DMP#10.11111/222334455",
  "SK": "AUGMENTATIONS",
  "runs": [
    {
      "augmenter_run_id": "2023-11-02_8fbfff73bc596b7e",
      "dmproadmap_related_identifiers": [
        {
          "confidence": "Absolute",
          "descriptor": "references",
          "identifier": "https://example.com/89f92b2307b441d2",
          "notes": [
            "the grant ID matched"
          ],
          "score": "100",
          "status": "pending",
          "type": "doi",
          "work_type": "software"
        }
      ],
      "id": "2023-11-02-dd486e25",
      "provenance": "Crossref",
      "timestamp": "2023-11-02T22:37:41Z"
    },
    {
     "augmenter_run_id": "2023-11-09_0fb5ef0a3f0fc06e",
     "dmproadmap_related_identifiers": [
       {
         "citation": "Solo, Han, Kenobi J.M., Obi Wan, Chewbacca. 2019. \"Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.\". [Data_paper]. <em>Datacite</em>. <a href=\"https://doi.org/77.6666/44a25d42\" target\"_blank\">https://doi.org/77.6666/44a25d42</a>.",
         "confidence": "High",
         "descriptor": "references",
         "identifier": "https://example.com/2504fce4dac05c14",
         "notes": [
           "the funding opportunity number matched",
           "contributor ORCIDs matched",
           "titles are similar"
         ],
         "score": 11,
         "status": "pending",
         "type": "doi",
         "work_type": "dataset"
        }
      ],
      "id": "2023-11-09-bc07739e",
      "provenance": "Datacite",
      "timestamp": "2023-11-09T17:55:34Z"
    }
  ]
}
```

## Curation

The new DMPTool ReactJS UI pages display a DMP's related works to the administrator where they can review and either "accepted" or "rejected" the suggested augmentation. 

The DMP ID's augmentations are combined onto the DMP ID JSON as the `dmphub_modifications` array. 

When an augmentation is "accepted" within the UI, it is copied to the relevant section of the DMP ID record. When an augmentation is "rejected", it is left within the DMP ID's augmentations record, but is filtered out within the UI on subsequent page refreshes.