
AUGMENTERS record

The `AugmentationScheduler` function finds DMP IDs that may have related research outputs OR funder award information available. It runs every night at midnight via a scheduled EventBus rule.

Scoring:
Here are the confidence ratings and reasons/notes that are assigned to related works. These will be refined during the pilot project:
A confidence rating of Absolute means that we had either a match on the Grant id or the DMP ID itself. The possible reason notes are: the grant ID matched or the DMP ID matched

Confidence ratings of High (score: > 10), Medium (score:  between 6 and 10) or Low (score:  between 3 and 5) have some combination of the following reasons/notes (and * their relevant score values):
* the funding opportunity number matched (score: 5)
* contributor ORCIDs matched (score: 2 per ORCID)
* contributor names and affiliations matched (score: 1 per contributor)
* repositories matched (score: 1 per repository)
* keywords matched (score: 1)
* titles are similar (score: 5 or 2 depending on the NLP score)
* abstracts are similar (score: 5 or 2 depending on the NLP score)


Related Works:
- **Event `detail_type` trigger**: 'RelatedWorkScan'
- **Parameters**: The following rules determine whether or not a DMP may have related works available
  - The DMP's project end date is within the next year
  - The DMP does not have a project end date specified but was registered over a year ago
  - The project end date or registration date are NOT more than 3 years ago
  
When a DMP is ready to be processed, the AugmentationScheduler publishes a message to the relevant Augmenter. The Augmenters may listen for either a `RelatedWorkScan` or an `AwardScan`.

For example:
```json
{
  "time": "2023-10-17T23:19:26Z",
  "source": "dmphub.uc3dev.cdlib.net:lambda:event_publisher",
  "detail_type": "RelatedWorkScan",
  "detail": {
    "run_id": "2023-10-17_b3a85409d2b49ebe",
    "augmenter": "AUGMENTERS#datacite",
    "dmp_pk": "DMP#bogus_datacite_test_1"
  },
  "event_bus_name": "arn:aws:events:us-west-2:MY_ACCOUNT:event-bus/uc3-dmp-hub-dev-regional-eventbridge-eventbridge"
}
```

Registered Augmenters:
AUGMENTERS#datacite
