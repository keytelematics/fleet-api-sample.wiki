## Introduction
To be able to interact with the Fleet api you need to be authenticated first. There are two way to do authenticated api calls again the api:

- User credentials (login with username and password to get access token)
- API Key (Created in the Fleet UI for a specific user)

Without the `x-access-token` or `x-api-key` headers on api calls will result in the api calls be rejected with `401 Unauthorized` responses.

Install the `@key-telematics/fleet-api-client` NPM package into your project if you have not yet.

```
npm install @key-telematics/fleet-api-client
```

## Credentials

To authenticate against the api there are two ways to achieve this:

- User Credentials
- API Keys

You can choose any one of those to implement but we recommend the API Key option for ease of use.


### User Credentials

To setup the username credentials for make sure you have created or use the user account that will be used to issue access tokens for the api calls. Navigate to the expanded `Accounts` section, then select the `Users` item form the menu like below:

[[images/login_credentials.png|alt=login_credentials]]

Select or create a `User` you want to use and save the email and password.

**Example of usage**

First add the required imports:
```
import { AuthClient, EntitiesClient } from '@key-telematics/fleet-api-client';
```

Then add the following:
```
const authClient = new AuthClient({
    url: 'https://api.eu1.kt1.io/fleet/v2'
});

// response contains tokens needed
const response = await authClient.signIn({ username: 'username', password: 'password' });  
```

The response above will be structured like this
```
{
    idToken: '123456789',
    accessToken: '123456789',
    refreshToken: '123456789',
    users: [...]
}
```

Now that you have logged in you can use the access token to call the Fleet Api.

```
const api = {
    entities: new EntitiesClient({
        url: basePath,
        accessToken: response.accessToken
    }),
};

const devices = await api.entities.listDevices('owner-id-here', 0, 100);

console.log(devices);
```

That's it, you can now call the api authenticated with a user's credentials and access token.


### API Key

To setup the API key for a user first login on the Fleet UI. Then navigate to the expanded `Accounts` section, then select the `Users` item form the menu like below:

[[images/api_key.png|alt=api_key]]


Select the user you want to add the API key for in the list and the details section will be shown to the right. Under the `Information` section you will find the `API KEYS` section to add API Keys.

[[images/api_key_2.png|alt=api_key_2]]


Click on the `edit` icon in the top right corner of the `API KEYS` section. You will then be presented with a field called `Keys` and a button called `Add`.

[[images/api_key_3.png|alt=api_key_3]]

You will then be presented by modal that requires a `Name` for the API key you want to add.

[[images/api_key_4.png|alt=api_key_4]]

After providing a `Name` and clicking on `OK` the following modal will show with the API key required for api calls.

[[images/api_key_5.png|alt=api_key_5]]


Make sure to store this key in a safe place as it will not be displayed again after closing this modal or you would have to repeat the process and get a new key.


Now that you have your API key you can start interacting with the api to retrieve the required data for your integration. 

**Example of usage**

First add the required imports:
```
import { EntitiesClient } from '@key-telematics/fleet-api-client';
```

Then add the following:
```
const api = {
    entities: new EntitiesClient({
        url: 'https://api.eu1.kt1.io/fleet/v2',
        apiKey: 'your-api-key-here'
    }),
};

const devices = await api.entities.listDevices('owner-id-here', 0, 100);

console.log(devices);
```
