Deduplication service
===

<!-- MarkdownTOC -->

1. [Introduction](#introduction)
1. [Request example](#request-example)
1. [Location and version](#location-and-version)
1. [Limitations](#limitations)
    1. [Request method](#request-method)
    1. [Request size](#request-size)
1. [Bugs and feedback](#bugs-and-feedback)

<!-- /MarkdownTOC -->

<a name="introduction"></a>
# Introduction

The `dedupe` method of the API offers a way of detecting several types of duplicate records in primary biodiversity data sets. Apart from proper record duplicates, this method also provides a way of detecting, flagging and/or removing potential or partial duplicates -- *i.e*, records that have the same information in certain key fields.

This method works asynchronously, meaning that the API returns almost as soon as the file has been uploaded to the server and lets the hard work for background threads. Notifications of results are later delivered via email to the user.

<a name="request-example"></a>
# Request example

This is a typical request sending a small file via cURL.

```bash
curl -X POST -H "Content-Type: text/csv" --data-binary @file.csv http://<service_url>/api/<version>/dedupe?action=remove&duplicates=strict&email=foo@bar.baz&id=occurrenceid
```

<a name="location-and-version"></a>
# Location and version

See the [documentation home page](http://www.github.com/VertNet/dedupe/wiki) for information on the current URL to access the service.

<a name="limitations"></a>
# Limitations

<a name="request-method"></a>
## Request method

Only `POST` methods are allowed. `GET` isn't designed to send large content, and any other method doesn't really make sense in this context.

<a name="request-size"></a>
## Request size

[According to the Google App Engine docs](https://cloud.google.com/appengine/docs/python/how-requests-are-handled#Python_Quotas_and_limits), there is a 32Mb limit on request size. So, files larger than 32Mb will fail.


<a name="bugs-and-feedback"></a>
# Bugs and feedback
Asynchronous tasks are a bit tricky in the sense that the user cannot know if the process is running smoothly or if something wrong happened. The service has been designed to inform promptly of any failure that could happen during the de-duplication process, both to the user and the service administrator, but it is very difficult to foresee all that can potentially go wrong, and the service may break without notice.

If, for some reason, you don't receive a notification of your file being ready after 24h, please create a new issue in the code repository http://www.github.com/vertnet/dedupe/issues and/or send us an email at vertnetinfo@vertnet.org