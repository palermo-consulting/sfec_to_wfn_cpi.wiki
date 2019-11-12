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

![](https://raw.githubusercontent.com/palermo-consulting/sfec_to_wfn_cpi/master/img/compoundemployee_parameters.png)
