## Redo services initialisation
* to make e.g. DataStoreService with Sardine dependency optional
* to make SDK easily extensible - to pass GoodData to service constructors, not to extend GoodData

## Too Many Requests Handling (429)
* Apache HTTP Client `ConnectionBackoffStrategy`?