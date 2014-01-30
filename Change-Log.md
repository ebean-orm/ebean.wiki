## 3.3.1 (RC2 released 31 Jan 2014)
API Changes
- Removed MetaQueryStatistic, MetaAutoFetchStatistic and MetaAutoFetchTunedQueryInfo
- Added MetaInfoManager API, MetaObjectGraphNodeStats, MetaQueryPlanOriginCount etc
- Make Transaction interface extend Closeable
- Deprecated QueryListener, please use findIterate() or findVisit() instead
- Remove Query.UserIndex and related methods (unused Lucene references including)

Refactoring
- Refactor internals of batch lazy loading and query fetches
- Refactor of query plan hash - add HashQueryPlan, HashQuery etc
- Change *ToMany lazy loading to not use the parent entity/table

Major Bugs
- (#73) Fixed DB Connection pool issue (in Azure Cloud platform with aggressive network timeout)

Bug Fixes and changes
- Change classPath scan to support searching manifest (maven surefire plugin)
- Default classPath scan to include all jars (hopefully better default)
- Add reading/setting of namingconvention.schema from ebean.properties
- Fix for DataSourcePool trim idle connections not firing frequently 
- Fix for Issue 72 - Bug - models.Role cannot be cast to java.util.Map 
- Fix for issue 68 - findRowCount sql error when using a @Formula prope… 
- Fix for Issue 62 - Query.setId should not return all results for null… 
- Fix for issue 49 - Query parsing error for SELECT something * 1.5 AS … 
- Fix for issue 46 - Persistence Context Cache not cleared when deletin… 
- Fix for Issue 40 - Expr does not have a betweenProperties(...) method.