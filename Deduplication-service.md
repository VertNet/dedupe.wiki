Deduplication service
===

<!-- MarkdownTOC -->

1. [Introduction](#introduction)
1. [Process](#process)
    1. [Service initialization](#service-initialization)
    1. [File parsing](#file-parsing)
1. [Location and version](#location-and-version)
1. [Bugs and feedback](#bugs-and-feedback)

<!-- /MarkdownTOC -->

<a name="introduction"></a>
# Introduction

The `dedupe` method of the API offers a way of detecting several types of duplicate records in primary biodiversity data sets. Apart from proper record duplicates, this method also provides a way of detecting, flagging and/or removing potential or partial duplicates -- *i.e*, records that have the same information in certain key fields.

This method works asynchronously, meaning that the API returns almost as soon as the file has been uploaded to the server and lets the hard work for background threads. Notifications of results are later delivered via email to the user.

<a name="process"></a>
# Process

The whole process of this API is divided into two parts: service initialization and file parsing.

<a name="service-initialization"></a>
## Service initialization

Main document: [https://github.com/VertNet/dedupe/wiki/1.-Service-initialization](https://github.com/VertNet/dedupe/wiki/1.-Service-initialization)

Handled by the `dedupe.DedupeAPI` module, this first part is in charge of taking the file and associated parameters from the user's request, parse them, store the file in Google Cloud Storage and launch the workers that will do the actual job.

<a name="file-parsing"></a>
## File parsing

Main document: [https://github.com/VertNet/dedupe/wiki/2.-File-parsing](https://github.com/VertNet/dedupe/wiki/2.-File-parsing)

This second part, which runs asynchronously, is in charge of actually parsing the file in search for duplicates, and of preparing the requested output.

<a name="location-and-version"></a>
# Location and version

See the [documentation home page](http://www.github.com/VertNet/dedupe/wiki) for information on the current URL to access the service.

<a name="bugs-and-feedback"></a>
# Bugs and feedback
Asynchronous tasks are a bit tricky in the sense that the user cannot know if the process is running smoothly or if something wrong happened. The service has been designed to inform promptly of any failure that could happen during the de-duplication process, both to the user and the service administrator, but it is very difficult to foresee all that can potentially go wrong, and the service may break without notice.

If, for some reason, you don't receive a notification of your file being ready after 24h, please create a new issue in the code repository http://www.github.com/vertnet/dedupe/issues and/or send us an email at vertnetinfo@vertnet.org