## Introduction
The Export Tasks are used to retrieve raw (i.e. pre-processed) data from the backend servers. Therefore some values in the Export Task data fields (e.g. Asset Odometers, Analog values) may differ on the UI to the raw value. For example the odometer value in the export task may be from the device (odometer), or a counter value (odo_counter), not the asset value. This, plus any other value in the Export Task, should be compensated with offsets/calculations for from the Export Task raw data.


When a GET is performed, the data is removed automatically from the queue. However, if a DEL is not sent, the data will be sent again after a couple of minutes. 

When a DEL is performed, the data is permanently removed from the queue.

If data is not available, or the incorrect reference/ID is used, a "500" error will be returned. The task uses a long poll process, and if there is no data in the queue, will wait up to 45s before responding. If data is added to the queue during the delay, this will be sent out before the end of the 45s. If there is no data within 45s, then a 500 error is returned.

## Authentication

Before any data can be retrieved from the export task you need to have the api key ready to provide in the request to the endpoint. There are two ways to achieve this:

- Query string Parameter and
- HTTP Header

### Querystring Parameter
A query parameter called token must be added containing the the API key.

```
https://export.us1.kt1.io/v2/stream?token=b5d73d4562a057f9ea14d0d56278055c1
```

### HTTP Header
A header must be added called x-access-token containing the API key.

```
GET /v2/stream HTTP/1.1
x-access-token: 6b3e159c04c240c2a4483f2a357a834e
host: export.us1.kt1.io
```

## Credentials

### HTTP Credentials

To get the credentials for the HTTP method after creation, select the export task from the list. To the right the details for the task will be shown with a `Credentials` button.

[[images/export_task_http_4.png|alt=export_task_http_4]]
 
To show the credentials modal, click on the `Credentials` button.

[[images/export_task_http_5.png|alt=export_task_http_5]]

Listed in the modal are the following:

- The endpoint required to get the stream data from
- The api key required for auth against the endpoint to access the stream data


### Firehose Credentials

To get the credentials for the Firehose method after creation, select the export task from the list. To the right the details for the task will be shown with a `Credentials` button.


[[images/export_task_firehose_4.png|alt=export_task_firehose_4]]


Listed in the modal are the following:

- The AWS IAM policy required in order for the export task to write to the bucket

## Implementation
To export data from the KeyTelematics system an export task needs to be created. There are two options available:

- HTTP
- Firehose

[[images/export_task_menu.png|alt=export_task_menu]]

1. To get started go to the Export Task section in the left hand side menu and click on it
2. Click on the `+` in the top right hand corner to open the creation modal
3. Continue with the process for each option until the export task is created and listed in the export tasks section

### HTTP Method

[[images/export_task_http.png|alt=export_task_http]]

1. **Name**: Enter the name of the export task
2. **Mode**: Select the `HTTP` mode from the list
3. **Client**: Enter the client name and select it from the list
4. **Next**: Click next

[[images/export_task_http_2.png|alt=export_task_http_2]]

1. **Documents**: Select all the documents you want to get data for in the export task
2. **Document Version**: Select in the dropdown `v2 (Latest)` to use the latest version of export task documents
3. **Assets**: Type the asset name in the field or type 'Any Vehicle' to use all Vehicle assets
4. **Next**: Click next

[[images/export_task_http_3.png|alt=export_task_http_3]]

1. **Review**: Review all the options chosen in previous steps
2. **Finish**: To finish the creation process, click `Finish`
3. **Continue**: The export task is now ready to be consumed with the configured method

### Firehose Method

[[images/export_task_firehose.png|alt=export_task_firehose]]

1. **Name**: Enter the name of the export task
2. **Mode**: Select the `Firehose` mode from the list
3. **Next**: Click next

[[images/export_task_firehose_2.png|alt=export_task_firehose_2]]

1. **Documents**: Select all the documents you want to get data for in the export task
2. **Document Version**: Select in the dropdown `v2 (Latest)` to use the latest version of export task documents
3. **Clients**: Type the client name in the field or type 'Any' to use all clients
4. **Endpoint Type**: Select in the dropdown `HTTP` or `S3` if you want to download the data from an S3 bucket
5. **Destination URL**: Enter the destination url where the data from firehose needs to be posted to
6. **Access Key (optional)**: Enter a access key created by you to use for validation purpose on the destination url when data is posted to validate the data is coming from the export task, else reject the post
7. **Content Encoding**: Select from the dropdown `GZIP` if the content should be gzipped else select `Disabled` if not required
8. **Paramaters (optional)**: Enter parameters that need to be sent along to the destination url in the headers of the request, seperated with new lines
9. **Next**: Click next

[[images/export_task_firehose_3.png|alt=export_task_firehose_3]]

1. **Review**: Review all the options chosen in previous steps
2. **Finish**: To finish the creation process, click `Finish`
3. **Continue**: The export task is now ready to be consumed with the configured method


## Additional Options

Here are a few additional options that can be added on top of the original request when implementing the export task.

### Compression

The HTTP Export Task supports gzip compression of its responses. This can be enabled by adding the 'accept-encoding' header to the request.
```
accept-encoding: gzip
```

### Keep alive

The HTTP Export task supports HTTP Keep-alive allowing for subsequent queries to be significantly faster as existing connections are reused. This can be enabled by adding the 'connection' header to the request. This must be used in conjunction with a client that supports the reuse of HTTP connections.

```
connection: keep-alive
```

## Examples

Example of the request needed to successfully consume a batch of the stream data.

First get the data from the stream and process the results. 

```
curl --request GET \
    --url 'https://exporttaskdomain/v2/stream/ \'
    --header 'x-access-token: KeyProvidedToken'
```

Then after processing be sure to send back the following response within `2 minutes` to let the API know the data have been consumed.

```
curl --request DELETE \
  --url https://exporttaskdomain/v2/stream/{GET_response.id}\
  --header 'x-access-token: KeyProvidedToken'
```

Repeat the `GET` operation until the `id` field is `undefined` or not in the response with `items` array being empty, this way you know that you have reached the end of the stream batches and there are no more data to consume.


## AWS Firehose Notice

When making use of the firehose export task implementation the following applies or the batch wont be consumed successfully

After consuming the batch data you need to return a `HTTP 200` response.

With the `HTTP 200` response you need to return in the body:
```
{
    // The request id received from the batch by firehose
    'requestId': '123456',

    // The timestamp when the batch was consumed by your app
    'timestamp': 123213213
}
```
Only after returning this will Firehose mark the batch as `delivered successfully` in AWS.