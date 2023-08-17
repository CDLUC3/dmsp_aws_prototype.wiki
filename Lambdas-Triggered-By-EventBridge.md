[<- Home](home)

The DMPHub system abstracts calls to external systems so that they can be called in an asynchronous manner. This prevents the DMPHub from being impacted by slow response times or situations when an external service happens to be offline.

The PostDmps `POST v0/dmps`, PutDmp `PUT v0/dmps/{dmp_id}` and DeleteDmp `DELETE v0/dmps/{dmp_id}` API Lambdas all publish events to the EventBridge that trigger the EzidPublisher Lambda. The PutDmp `PUT v0/dmps/{dmp_id}` also triggers the Citer Lambda if the updated DMP ID metadata contains `dmproadmap_related_identifiers` that are DOIs and have not yet been cited.

Here is an example event:
```
{
  "version": "0",
  "id": "5c9a3747-293c-59d7-dcee-a2210ac034fc",
  "detail-type": "EZID update",
  "source": "example.com:lambda:event_publisher",
  "account": "1234567890",
  "time": "2023-02-14T16:42:06Z",
  "region": "us-west-2",
  "resources": [],
  "detail": {
    "PK": "DMP#doi.org/10.12345/ABC123z9",
    "SK": "VERSION#latest",
    "dmphub_provenance_id": "PROVENANCE#example",
    "dmproadmap_links": {
      "download": "https://example.com/api/dmps/12345.pdf",
    },
    "dmphub_updater_is_provenance": false
  }
}
```

Please note that these Lambdas don't return a response. If a fatal error occurs, the email address defined in the `/uc3/dmp/hub/[env]/AdminEmail` SSM parameter is sent a message with the error details. The admin can then check the logs for more information.

## EZID Publisher

This Lambda manages interaction with the [EZID system](https://ezid.cdlib.org/doc/apidoc.html) which we use to register our DMP IDs (aka DOIs). The DMPHub preassigns its own DMP ID values using the shoulder stored in the SSM parameter store (e.g. shoulder: '10.12345' and a randomly generated id like 'ABC123z9' would result in a DMP ID of `https://doi.org/10.12345/ABC123z9`).

**Triggered when:** `detail-type == 'EZID update' && source == 'example.com:lambda:event_publisher' && SK == 'VERSION#latest'`

Please see the [installation instructions](https://github.com/CDLUC3/dmp-hub-cfn/wiki/installation-and-setup#ezid-credentials) for all of the SSM parameters needed by the EzidPublisher.

Please see the EzidPublisherFunction in the [SAM template](https://github.com/CDLUC3/dmp-hub-cfn/blob/main/src/sam/template.yaml) for the definition of both the Lambda and it's event trigger.

Please see the [SAM Lambda code](https://github.com/CDLUC3/dmp-hub-cfn/blob/main/src/sam/functions/ezid_publisher/app.rb) for details.

### Pausing communications with EZID
The EzidPublisher functionality can be 'paused' in the event that the EZID system is offline (e.g. for system maintenance) by setting the 'EzidPaused' SSM parameter to true. This will cause the EzidPublisher to skip sending the DMP ID metadata to EZID.

The EventBridge Archive retains a copy of every event with a `detail-type` == `EZID update`. These events are retained for 7 days. When EZID submissions have been paused, you can replay events fro the archive when EZID is back online.

To pause EZID submissions run:
- `aws ssm put-parameter --name /uc3/dmp/hub/[env]/EzidPaused --type String --value true --overwrite`

Please note that an email is sent to the address defined in the `/uc3/dmp/hub/[env]/AdminEmail` SSM parameter to let them know which events were fired during the pause.

When EZID is back online, you can replay the events by:
- `aws ssm put-parameter --name /uc3/dmp/hub/[env]/EzidPaused --type String --value false --overwrite`
- `aws events start-replay --event-source-arn [Archive ARN] --event-start-time "2023-08-16T13:15:00" --event-end-time "2023-08-16T13:35:00" --replay-name "resumeEZID-2023-08-16T13-32UTC" --destination "Arn=[EventBus ARN]"`

Note that times should be in UTC and the `--replay-name` should be unique!

If you do not reset the SSM parameter, the replay will just end up back in the Archive!

You can also use the AWS console to see if the archive has any events and to see the status of the replays.

## Citer

This Lambda fetches BibTex citation information for DOIs. 

**Triggered when:** `detail-type == 'Citation fetch' && source == 'example.com:lambda:event_publisher' && the record's SK == 'VERSION#latest'`

Note that the Citer will ONLY work with DOIs. It makes a `application/x-bibtex` request to the DOI. It then transforms the BibTex content using the Citeproc gem into a `Chicago-author-date` style citation.

Please see the CiterFunction in the [SAM template](https://github.com/CDLUC3/dmp-hub-cfn/blob/main/src/sam/template.yaml) for the definition of both the Lambda and it's event trigger.

Please see the [SAM Lambda code](https://github.com/CDLUC3/dmp-hub-cfn/blob/main/src/sam/functions/citer/app.rb) for details.
