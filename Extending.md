If you run into an _GoodData_ REST API area which is not covered by the current _GoodData Java SDK_ functionality, please **let us know** using the [Issue Tracker](../issues), we will try to cooperate with you to fill the missing pieces.

However there may be a situation you need to extend _GoodData Java SDK_ on your own.

## How to extend GoodData Java SDK

Lets create a generic REST service able to perform an HTTP get request to GoodData REST API and return the response as a string.

### Create a new _Service_

```java
public class RestService extends AbstractService {
    public RestService(final RestTemplate restTemplate) {
        super(restTemplate);
    }
    public String get(final String uri) {
        notNull(uri, "uri");
        return restTemplate.getForObject(uri, String.class);
    }
}
```

### Extend GoodData client

```java
public class MyGoodData extends GoodData {
    private final RestService service;
    public MyGoodData(final String login, final String password) {
        super(login, password);
        service = new RestService(getRestTemplate());
    }
    public RestService getRestService() {
        return service;
    }
}
```

Note: this functionality has been available since version 0.10.1-SNAPSHOT.