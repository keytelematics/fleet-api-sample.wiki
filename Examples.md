### HTTP Get

```
curl --request GET \
    --url 'https://exporttaskdomain/v2/stream/ \'
    --header 'x-access-token: KeyProvidedToken'
```

### HTTP Delete

```
curl --request DELETE \
  --url https://exporttaskdomain/v2/stream/{GET_response.id}\
  --header 'x-access-token: KeyProvidedToken'
```