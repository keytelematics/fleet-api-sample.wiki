To export data from the KeyTelematics system an export task needs to be created. There are 2 options available:

- HTTP
- Firehose
  
  
  

[[https://github.com/keytelematics/fleet-api-sample/blob/main/docs/export_task_menu.png|alt=export_task_menu]]

1. To get started go to the Export Task section in the left hand side menu and click on it
2. Click on the `+` in the top right hand corner to open the creation dialog
3. Continue with the process for each option until the export task is created and listed in the export tasks section

  
  
  

### HTTP Method

[[https://github.com/keytelematics/fleet-api-sample/blob/main/docs/export_task_http.png|alt=export_task_http]]

1. **Name**: enter the name of the export task
2. **Mode**: select the `HTTP` mode from the list
3. **Client**: enter the client name and select it from the list
4. **Next**: Click next
  
  
  


[[https://github.com/keytelematics/fleet-api-sample/blob/main/docs/export_task_http_2.png|alt=export_task_http_2]]

1. **Documents**: select all the documents you want to get data for in the export task
2. **Document Version**: select in the dropdown `v2 (Latest)` to use the latest version of export task documents
3. **Assets**: type the asset name in the field or type 'Any Vehicle' to use all Vehicle assets
4. **Next**: Click next

[[https://github.com/keytelematics/fleet-api-sample/blob/main/docs/export_task_http_3.png|alt=export_task_http_3]]

1. **Review**: review all the options chosen in previous steps
2. **Finish**: To finish the creation process, click `Finish`
3. **Continue**: The export task is now ready to be consumed with the configured method
  
  
  

### Firehose Method

[[https://github.com/keytelematics/fleet-api-sample/blob/main/docs/export_task_firehose.png|alt=export_task_firehose]]

1. **Name**: enter the name of the export task
2. **Mode**: select the `Firehose` mode from the list
3. **Next**: Click next
  
  
  

[[https://github.com/keytelematics/fleet-api-sample/blob/main/docs/export_task_firehose_2.png|alt=export_task_firehose_2]]

1. **Documents**: select all the documents you want to get data for in the export task
2. **Document Version**: select in the dropdown `v2 (Latest)` to use the latest version of export task documents
3. **Clients**: type the client name in the field or type 'Any' to use all clients
4. **Endpoint Type**: select in the dropdown `HTTP` or `S3` if you want to download the data from an S3 bucket
5. **Destination URL**: enter the destination url where the data from firehose needs to be posted to
6. **Access Key (optional)**: enter a access key created by you to use for validation purpose on the destination url when data is posted to validate the data is coming from the export task, else reject the post
7. **Content Encoding**: select from the dropdown `GZIP` if the content should be gzipped else select `Disabled` if not required
8. **Paramaters (optional)**, enter parameters that need to be sent along to the destination url in the headers of the request, seperated with new lines
9. **Next**: Click next
  
  
  

[[https://github.com/keytelematics/fleet-api-sample/blob/main/docs/export_task_firehose_3.png|alt=export_task_firehose_3]]

1. **Review**: review all the options chosen in previous steps
2. **Finish**: To finish the creation process, click `Finish`
3. **Continue**: The export task is now ready to be consumed with the configured method



### HTTP Credentials

To get the credentials for the HTTP method after creation, select the export task from the list. To the right the details for the task will be shown with a `Credentials` button.
  
  
  

[[https://github.com/keytelematics/fleet-api-sample/blob/main/docs/export_task_http_4.png|alt=export_task_http_4]]
 
To show the credentials dialog, click on the `Credentials` button.
  
  
  

[[https://github.com/keytelematics/fleet-api-sample/blob/main/docs/export_task_http_5.png|alt=export_task_http_5]]
  
  
  

Listed in the dialog are the following:

- The endpoint required to get the stream data from
- The api key required for auth against the endpoint to access the stream data


### Firehose Credentials

To get the credentials for the Firehose method after creation, select the export task from the list. To the right the details for the task will be shown with a `Credentials` button.


[[https://github.com/keytelematics/fleet-api-sample/blob/main/docs/export_task_firehose_4.png|alt=export_task_firehose_4]]


Listed in the dialog are the following:

- The AWS IAM policy required in order for the export task to write to the bucket
