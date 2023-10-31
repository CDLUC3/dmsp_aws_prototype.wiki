
AUGMENTERS record

The `AugmentationScheduler` function finds DMP IDs that may have related research outputs OR funder award information available. It runs every night at midnight via a scheduled EventBus rule.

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
