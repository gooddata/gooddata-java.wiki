> This issue should be fixed. Should you encounter this error, please open a [new issue](https://github.com/gooddata/gooddata-java/issues/new).

### DataStoreService upload limitations
* gooddata-java issue: [DataStoreService call fails with 500](https://github.com/gooddata/gooddata-java/issues/248)
* GoodData internal issue: WA-6316

_The GoodData WebDAV Server_ unfortunately doesn't follow the [specification](http://www.webdav.org/specs/rfc2616.html) - section 8.2.3. After receiving the header part of the `PUT` request it should send either `100 - continue` or final response (i.e. `401` in case of yet unauthenticated request). Instead of that it doesn't send anything, but waits to receive the request body. The body is sent by GoodData Java SDK with 3s delay implemented in [HTTP Client](https://hc.apache.org). This has following results:

#### Upload fails when called first after GoodData object creation
In case the `PUT` on WebDAV is the first request, the client is not yet authenticated. The `PUT` with delay causes internal error on WebDAV (status `500`). Unfortunately the `InputStream` passed to `upload` method has been read. Such a case is signalized with `DataStoreException` and message similar to 
```
Got 500 while uploading to https://secure.gooddata.com/uploads/path_of_the_uploaded_file.
This can be known limitation, see https://github.com/gooddata/gooddata-java/wiki/Known-limitations 
```

If you met this, please change your code to do some other request first in order to get authenticated properly.

#### Upload waits for 3s when already authenticated
Since the _GoodData WebDAV_ never sends `100 - continue` response, every authenticated request suffers the 3s delay between sending header and body. 

There is a possibility to [configure shorter delay](https://github.com/gooddata/gooddata-java/tree/jmi-webdavtimeout), which on the other hand can cause a bit more cryptic exception reporting `stream closed`.