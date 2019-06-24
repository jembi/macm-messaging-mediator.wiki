Welcome to the macm-messaging-mediator wiki!

The mACM Messaging Mediator is an OpenHIM mediator that acts as an alert aggregator as specified in the [mACM IHE profile](https://wiki.ihe.net/index.php/Mobile_Alert_Communication_Management(mACM)). The mediator relies on a FHIR store for data persistence and supports third-party messaging services such Twilio and Clickatell for message sending. [Hearth](https://github.com/jembi/hearth) is the default FHIR store used by the mediator even though it is possible to replace it with an alternative FHIR store.
The mACM features supported are as follows:
* Mobile Report Alert [ITI-85]
* Query for Alert Status [ITI-84]
