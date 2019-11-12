# Delta Transmission Query Response Components

The query response has the following properties:

- `sfobject`: List of employees with sub-entities, returned as hierarchical XML
- `numResult`: Number of top-level results
- `hasMore`: Indicator if more results are available
- `querySessionId`: Query session ID for paging

As an example:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<S:Body xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
   <queryResponse xmlns="urn:sfobject.sfapi.successfactors.com" xmlns:ns2="urn:fault.sfapi.successfactors.com">
      <result>
         <sfobject>
             ...
		 </sfobject>
         <numResults>1</numResults>
         <hasMore>false</hasMore>
         <querySessionId>ef2af08a-978c-486f-b98a-b4aa48f6775c</querySessionId>
      </result>
   </queryResponse>
</S:Body>
```

The `Compound Employee` API returns employees (persons with employment) only. Persons without employment are excluded from extraction and not returned. This means that technical users (admin users) and employee dependents are not returned as `sfobject` by the API. But dependents are considered as a subelement of employees.



[<<Previous](Delta-Transmission-Query-Response)