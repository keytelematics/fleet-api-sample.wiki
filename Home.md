[[images/logo_white.png|alt=logo]]
## Introduction
Welcome to the Key Telematics Sample project wiki. This wiki outlines the sample project setup and data structures returned by the Fleet API and offers examples of usage and also demonstrating how to handle throttling responses.

The aim of this sample project is to demonstrate how to integrate with the Fleet API and make use of the Export tasks for both `Pull` and `Push` scenarios, where the pull method is "polling" over HTTP for data and stream and push is having an endpoint available to be hit from firehose to push data to your integration.

The project was built using:

- [Nodejs](https://nodejs.org/en/)
- [ExpressJS](https://expressjs.com/)
- [Typescript](https://www.typescriptlang.org/)
- [Axios](https://axios-http.com/docs/intro)
- [@key-telematics/fleet-api-client](https://www.npmjs.com/package/@key-telematics/fleet-api-client)


Documentation on the API can be found here: https://www.keytelematics.com/docs/fleet-api/v2/

It is highly recommended to make use of Fleet API v2 for any api calls and stream data, as well as making use of firehose and the push method instead of polling for data.

## Swagger

For more information on the Fleet API and endpoints you can download the swagger file from the following link: https://api.eu1.kt1.io/fleet/v2/swagger.json