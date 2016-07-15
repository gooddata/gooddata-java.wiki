## Upgrading to version 2.0
_Warning: version 2.0 has not been released yet, so the information below is not complete_
* the *Jackson JSON Processor* version raised from 2.7.0 to **2.8.0** 
* the *Spring Framework* version raised from 3.2.13.RELEASE to **4.3.1.RELEASE**
 * usage of spring 4.X was possible with version 1.0 using some tweaked `Closeable` wrapper for `GoodDataHttpClient` - this should be no longer necessary
* use set of strings for _tags_ instead of one string (returned by methods `getTags()` in `AbstractObj`, `Entry` and `Meta`)
* return type of `DataLoadingColumn.getColumnUri()` and `PartialMdArtifact.getStatusUri()` changed to String (return _URI string_ directly)
* removed *deprecated objects and methods*
 * feature flag support has been removed from `ProjectService` - use `FeatureFlagService` instead
 * FeatureFlagService.deleteFeatureFlag()` replaced by `FeatureFlagService.deleteProjectFeatureFlag()`
 * removed method `ProjectFeatureFlags.getItems` - use `isEnabled()` or `Iterable` interface
 * removed method `FeatureFlags.getFeatureFlags` - use `isEnabled()` or `Iterable` interface
 * `Warehouse.getJdbcConnectionString()` replaced by `Warehouse.getConnectionUrl()`
 * removed `Paging(final int offset, final int count, final String next)` constructor - ommit the count parameter
 * removed method `DatasetException.getDataset()` - use `getDatasets()` returning the collection instead of it's String representation


## Upgrading to version 1.0
* the *Jackson JSON Processor* version raised from 1.9 to **2.5.4**
* Maven group id changed to `com.gooddata`
```xml
<dependency>
    <groupId>com.gooddata</groupId>
    <artifactId>gooddata-java</artifactId>
    <version>${gooddata.version}</version>
</dependency>
```

## Version 0.x
* the *Jackson JSON Processor* version 1.9
* Maven group id is `cz.geek`
```xml
<dependency>
    <groupId>cz.geek</groupId>
    <artifactId>gooddata-java</artifactId>
    <version>${gooddata.version}</version>
</dependency>
```