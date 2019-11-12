# Query Parameters

These parameters are required to control Compound Employee API delta transmission.  

Delta transmission needs be enabled and requires always a date/time indication for the last synchronization as part of the *Where* clause when calling the `Compound Employee` API.

```sql
FROM CompoundEmployee
WHERE (last_modified_on > to_datetime(LastModifiedDate))
```

The query parameter `queryMode` and value `delta` needs to be passed to run the API in delta transmission mode.

```xml
<urn:param>
	<urn:name>queryMode</urn:name>
    <urn:value>periodDelta</urn:value>
</urn:param>
```

Be reminded that we use the XML notation, but this is not required in the CPI adapter, where the parameter name/value pair is entered into the Parameters text box as name=value, such as in the example below:

![](img/compoundemployee_parameters.png)

To indicate the period for **period-based delta transmission**, the parameter couple `fromDate ... toDate` is required as part of the ***Where*** clause together with the `last_modified_on` date when calling the API. This period couple parameter needs to be passed with an ***AND*** operator in the ***Where*** clause. From selection point of view, employees need to match either the `last_modified_on` or the period criterion in order to get selected.

```sql
FROM CompoundEmployee
	WHERE ( last_modified_on > to_datetime(LastModifiedDate)
    AND fromDate = to_date(FromDate, 'YYYY-MM-DD')
    AND toDate   = to_date(ToDate, 'YYYY-MM-DD') )
```

Note that the ***Where*** clause is dynamically generated in the Groovy Script named **WhereClauseBuilder**.  Inside the Groovy script is where the `last_modified_on`, `fromDate`, and `toDate` values are set.

[<<Previous](Delta-Transmission-Query-Request)

