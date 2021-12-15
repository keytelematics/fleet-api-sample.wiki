To make use of this project you first need to clone the repo.

```
git clone https://github.com/keytelematics/fleet-api-sample.git
```

When cloned you can use any editor to open the project, VS Code is highly recommended. After opening the project first install the dependencies.

```
npm install
```

## Setup

### Step 1

To create the local `sqlite` database, run the `create-database.js` file in the root of the project with the following command:
```
node create-database.js
```

This will create the database in the root of the project called `sampledb.sqlite`, then the `knex` migrations up to the latest migration wil be run last and create the needed tables.

### Step 2

This project makes use of `dotenv` and requires a `.env` file in the root of the project with the following variables:

| VARIABLE    | DESCRIPTION                                                                 |
|-------------|-----------------------------------------------------------------------------|
| EXPORT_TASK_HOST | The url of the stream endpoint to call for stream data |
| EXPORT_TASK_API_KEY | The api key created in the export tasks section in the UI |
| KEY_HOST    | The KeyTelematics api host to make request to                             |
| API_KEY    | The api key generated for the user to call the fleet api endpoints                              |
| OWNER_ID    | The id of the company that owns the devices and assets                      |
| EXPORT_TASK_AUTH_HEADER    | Auth header value added in the integration in the UI, leave empty if not used                      |

### Step 3

To run the project there are 2 options available listed below.

The pull implementation that makes use of calling the api and export task for data using HTTP calls:
```
npm run serve-pull
```
The push implementation that creates a `telemetry` endpoint and receives data from firehose over HTTP in batches:
```
npm run serve-push
```

Both options will first call the Fleet api to get `assets` and `devices`, there after depending on the option used the telemetry and change notifications mechanism will differ.


The project will start up with `nodemon` on port `5000`. The project will start up and do the following:

1. Load up environment variables specified in the `.env` file.
2. Create the `knex` instance to the `sqlite` database.
3. Set apiKey from the api key specified in the `.env` file.
4. Setup a basic endpoint with `express server`. 
5. Start fetching data from the KeyTelematics Fleet-Api.
6. Insert fetched data into the `sqlite` database.
7. The node app is now running and the basic `express` endpoint can be hit to view a summary of the data that was pulled from the api.

That concludes the setup of the project and needed files to run the project.

## What are Push and Pull?

The `push command` will do the following:

1. It will fetch `assets` and `devices` once over HTTP with throttle handling in place for `429 Too many request`.
2. It will setup a endpoint called `/firehose` and wait for `telemetry` to be posted to it from AWS firehose.


The `pull command` will do the following:

1. It will fetch `assets` and `devices` once over HTTP with throttle handling in place for `429 Too many request`.
2. Then it will fetch `telemetry` from the export-task in a continues `while` loop first sending a `GET` request and then a `DELETE` request end of the batch consume, and repeat if there are more data. All this happens over HTTP with `axios` and it functions like a `polling` mechanism.

## What should I use Push or Pull?

The `push method` is preferred over the `pull method`, because there is no need to implement api calls and polling mechanisms that would need to call the server continuously and put strain on server infrastructure. 

The push method will receive `telemetry` data as its becomes available in firehose and immediately post to the `/firehose` endpoint configured in the sample project. 

It is the quickest, easier and faster approach to consume `telemetry` or `change notifications` when `assets` or `devices` are updated and pushed to your implementation.


## Formats


### Telemetry Response

Example of the telemetry response object retrieved from the stream.
```
{
  "origin": {
    "id": "string",
    "name": "string",
    "err": {
      "message": "string"
    }
  },
  "date": "string",
  "received": "string",
  "active": "boolean",
  "linked": [
    {
      "id": "string",
      "name": "string",
      "type": "string",
      "err": {
        "message": "string"
      }
    }
  ],
  "zones": [
    {
      "id": "string",
      "name": "string",
      "type": "string",
      "err": {
        "message": "string"
      }
    }
  ],
  "routes": [
    {
      "id": "string",
      "name": "string",
      "err": {
        "message": "string"
      }
    }
  ],
  "state": {},
  "spd": {
    "rd": "number (double)",
    "mx": "number (double)",
    "un": "number (double)"
  },
  "location": {
    "lon": "number (double)",
    "lat": "number (double)",
    "speed": "number (double)",
    "altitude": "number (double)",
    "heading": "number (double)",
    "accuracy": "number (double)",
    "address": "string",
    "age": "number (double)",
    "gc": {
      "rd": "string",
      "sb": "string",
      "tw": "string",
      "pr": "string",
      "pc": "string",
      "ct": "string"
    }
  },
  "telemetry": {},
  "counters": {},
  "io": {}
}
```

### Asset Response

Example of the asset response object retrieved from the stream.
```
{
  "id": "string",
  "owner": {
    "id": "string",
    "name": "string",
    "type": "string",
    "err": {
      "message": "string"
    }
  },
  "name": "string",
  "assetType": {
    "id": "string",
    "name": "string",
    "err": {
      "message": "string"
    }
  },
  "color": "string",
  "tags": [
    "string"
  ],
  "costCentre": {
    "id": "string",
    "name": "string",
    "err": {
      "message": "string"
    }
  },
  "ratingProfile": {
    "id": "string",
    "name": "string",
    "err": {
      "message": "string"
    }
  },
  "assetStateProfiles": [
    {
      "id": "string",
      "name": "string",
      "err": {
        "message": "string"
      }
    }
  ],
  "overspeedProfile": {
    "id": "string",
    "name": "string",
    "err": {
      "message": "string"
    }
  },
  "groups": [
    {
      "id": "string",
      "name": "string",
      "err": {
        "message": "string"
      }
    }
  ],
  "categories": [
    {
      "id": "string",
      "name": "string",
      "err": {
        "message": "string"
      }
    }
  ],
  "sharedWith": [
    {
      "id": "string",
      "name": "string",
      "err": {
        "message": "string"
      }
    }
  ],
  "assetTag": {
    "id": "string",
    "name": "string",
    "err": {
      "message": "string"
    }
  },
  "state": "string",
  "fields": {},
  "parameters": {
    "overspeed": "number (double)",
    "overspeedTolerance": "number (double)",
    "excessiveIdle": "number (double)",
    "borders": [
      "string"
    ],
    "analogs": [
      {
        "id": "string",
        "name": "string",
        "ioType": "string",
        "minRange": "number (double)",
        "maxRange": "number (double)",
        "rangeDebounce": "number (double)"
      }
    ]
  }
}
```

### Trip Response

Example of the trip response object retrieved from the stream.
```
{
  "id": "string",
  "asset": {
    "id": "string",
    "name": "string",
    "err": {
      "message": "string"
    }
  },
  "assetType": {
    "id": "string",
    "name": "string",
    "err": {
      "message": "string"
    }
  },
  "tripType": "string",
  "dateStart": "string",
  "dateEnd": "string",
  "start": {
    "lon": "number (double)",
    "lat": "number (double)",
    "address": "string",
    "counters": {}
  },
  "end": {
    "lon": "number (double)",
    "lat": "number (double)",
    "address": "string",
    "counters": {}
  },
  "stats": {
    "driveTime": "number (double)",
    "idleTime": "number (double)",
    "distance": "number (double)"
  },
  "rating": {
    "profile": "string",
    "score": "number (double)",
    "penalties": [
      {
        "id": "string",
        "name": "string",
        "instances": "number (double)",
        "score": "number (double)",
        "max": "number (double)",
        "cost": "number (double)"
      }
    ]
  },
  "records": "number (double)",
  "linkedAssets": [
    {
      "id": "string",
      "name": "string",
      "type": "string",
      "err": {
        "message": "string"
      }
    }
  ],
  "maxes": {}
}
```

### Event Response

Example of the event response object retrieved from the stream.
```
{
  "id": "string",
  "owner": {
    "id": "string",
    "name": "string",
    "type": "string",
    "err": {
      "message": "string"
    }
  },
  "origin": {
    "id": "string",
    "name": "string",
    "type": "string",
    "err": {
      "message": "string"
    }
  },
  "linked": [
    {
      "id": "string",
      "name": "string",
      "type": "string",
      "err": {
        "message": "string"
      }
    }
  ],
  "alerts": [
    {
      "id": "string",
      "name": "string",
      "type": "string",
      "err": {
        "message": "string"
      }
    }
  ],
  "notify": [
    {
      "id": "string",
      "name": "string",
      "err": {
        "message": "string"
      }
    }
  ],
  "media": [
    {
      "input": "string",
      "date": "string",
      "user": {
        "id": "string",
        "name": "string",
        "err": {
          "message": "string"
        }
      },
      "mediaType": "string",
      "status": "string",
      "filename": "string",
      "error": "string"
    }
  ],
  "eventDate": "string",
  "creationDate": "string",
  "modifiedDate": "string",
  "eventClass": "string",
  "eventType": "string",
  "handledBy": {
    "date": "string",
    "user": {
      "id": "string",
      "name": "string",
      "err": {
        "message": "string"
      }
    }
  },
  "comments": [
    {
      "date": "string",
      "user": {
        "id": "string",
        "name": "string",
        "err": {
          "message": "string"
        }
      },
      "comment": "string"
    }
  ],
  "details": {}
}
```