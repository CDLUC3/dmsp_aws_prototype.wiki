[<- Home](home)

The DMPHub system abstracts calls to external systems so that they can be called in an asynchronous manner. This prevents the DMPHub from being impacted by slow response times or situations when an external service happens to be offline.

The PostDmps `POST v0/dmps`, PutDmp `PUT v0/dmps/{dmp_id}` and DeleteDmp `DELETE v0/dmps/{dmp_id}` API Lambdas all publish events to the EventBridge that trigger the EzidPublisher, PdfDownloader and/or ProvenanceNotifier based on the contents of `detail` portion of the event. Here is an example event:
```
{
  "version": "0",
  "id": "5c9a3747-293c-59d7-dcee-a2210ac034fc",
  "detail-type": "DMP change",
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

## EZID Publisher

This Lambda manages interaction with the [EZID system](https://ezid.cdlib.org/doc/apidoc.html) which we use to register our DMP IDs (aka DOIs). The DMPHub preassigns its own DMP ID values using the shoulder stored in the SSM parameter store (e.g. shoulder: '10.12345' and a randomly generated id like 'ABC123z9' would result in a DMP ID of `https://doi.org/10.12345/ABC123z9`).

**Triggered when:** `detail-type == 'DMP change' && source == 'example.com:lambda:event_publisher' && SK == 'VERSION#latest'`

The EzidPublisher functionality can be 'paused' in the event that the EZID system is offline (e.g. for system maintenance) by setting the 'EzidPaused' SSM parameter to true. This will cause the EzidPublisher to re-publish the event so that it gets stashed in the EventBridge Archive. It does this by changing the `detail-type = 'paused'`

Please see the [installation instructions](https://github.com/CDLUC3/dmp-hub-cfn/wiki/installation-and-setup#ezid-credentials) for all of the SSM parameters needed by the EzidPublisher.

Please see the EzidPublisherFunction in the [SAM template](https://github.com/CDLUC3/dmp-hub-cfn/blob/main/src/sam/template.yaml) for the definition of both the Lambda and it's event trigger.

Please see the [SAM Lambda code](https://github.com/CDLUC3/dmp-hub-cfn/blob/main/src/sam/functions/ezid_publisher/app.rb) for details.

## PDF Downloader

This Lambda fetches the PDF narrative document that the DMP ID metadata describes from the provenance system (e.g. DMPTool). This allows us to maintain a copy of the narrative document that is associated with the current version of the metadata. It only does this in scenarios where the metadata contains a `"dmproadmap_links": { "download": "http://example.com/api/v2/dmps/12345.pdf" }` download link and the provenance definition in the DynamoDB table contains a `downloadUri` (and `tokenUri` if applicable).

**Triggered when:** `detail-type == 'DMP change' && source == 'example.com:lambda:event_publisher' && dmpoadmap_links contains a "download" entry'`

Note that the PdfDownloader will ONLY download the PDF specified in the `dmpoadmap_links` entry if the domain of that link matches the `downloadUri` specified on the Provenance item in the DynamoDB table!

Please see the [Database wiki page](https://github.com/CDLUC3/dmp-hub-cfn/wiki/Database#sample-provenance-item) for a description of the Provenance item to setup the `downloadUri`.

Please see the [installation instructions](https://github.com/CDLUC3/dmp-hub-cfn/wiki/Installation-and-Setup#external-systems) for all of the SSM parameters needed if the Provenance system requires you to authenticate via the `tokenUri`.

Please see the PdfDownloaderFunction in the [SAM template](https://github.com/CDLUC3/dmp-hub-cfn/blob/main/src/sam/template.yaml) for the definition of both the Lambda and it's event trigger.

Please see the [SAM Lambda code](https://github.com/CDLUC3/dmp-hub-cfn/blob/main/src/sam/functions/pdf_downloader/app.rb) for details.

## Provenance Notifier

This Lambda sends updates back to the system of Provenance. For example, if the DMPTool owns a DMP in the DMPHub and a funder API adds a grant id to the DMP's metadata, then the ProvenanceNotifier will send that grant id back to the DMPTool.

**Triggered when:** `detail-type == 'DMP change' && source == 'example.com:lambda:event_publisher' && dmphub_updater_is_provenance == true`

Note that the ProvenanceNotfier will ONLY send an update back to the system of Provenance if the change was made by anyone other than the system of provenance and if the provenance item in the DynamoDB table has defined a `redirectUri` (and `tokenUri` if applicable).

Please see the [Database wiki page](https://github.com/CDLUC3/dmp-hub-cfn/wiki/Database#sample-provenance-item) for a description of the Provenance item to setup the `download_uri`.

Please see the [installation instructions](https://github.com/CDLUC3/dmp-hub-cfn/wiki/Installation-and-Setup#external-systems) for all of the SSM parameters needed if the Provenance system requires you to authenticate via the `tokenUri`.

Please see the ProvenanceNotifierFunction in the [SAM template](https://github.com/CDLUC3/dmp-hub-cfn/blob/main/src/sam/template.yaml) for the definition of both the Lambda and it's event trigger.

Please see the [SAM Lambda code](https://github.com/CDLUC3/dmp-hub-cfn/blob/main/src/sam/functions/provenance_notifier/app.rb) for details.