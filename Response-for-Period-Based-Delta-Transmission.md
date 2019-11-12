# Query Response for Period-Based Delta Transmission



## Criteria for Employee Selection

In **period-based delta transmission,** the `Compound Employee` API considers not only retroactive changes but also employees for which changes become effective in the provided period. But, changes are ignored, that become effectLve after the period.

In period-based delta transmission, the following criteria are considered to determine relevant employees for **selection**:

- Time slices starting **within** the provided period (like 3rd ***Personal Info*** time slice in figure) or

- Changed time slices starting **before** the period (like 2nd ***Job Info*** time slice in figure) or

- Changes of not effective dated entities

![](img\period_based_employee_selection.png)



## Data Retrieval of Selected Employee

For the **selected** employees `Compound Employee` API returns the following relevant data

- All time slices that intersect with the provided period (see 2nd and 3rd ***Personal Info*** time slice and 3rd ***Job Info*** time slice in figure)

- All time slices that start before the provided period and were changed (see 2nd ***Job Info*** time slice in figure)

- All changed not effective dated entities

![](img\period_based_employee_data_selection.png)

**Not effective-dated objects** such as national IDs or email are returned, if these are changed after the given `last_modified_on` timestamp for the last replication.



## Sample Reponse

In the example below, a delta transmission response of Compound Employee API is shown, in which an employee is returned who married on June 1, 2014.

```xml
<person>
	<action>NO CHANGE</action>
	<created_by>root</created_by>
	<created_on_timestamp>2014-05-14T07:20:55.000Z</created_on_timestamp>
	<last_modified_by>root</last_modified_by>
	<last_modified_on>2014-05-14T07:20:55.000Z</last_modified_on>
	<last_saved_on>2014-05-14T07:21:02.793Z</last_saved_on>
	<logon_user_id>261</logon_user_id>
	<logon_user_is_active>true</logon_user_is_active>
	<logon_user_name>261</logon_user_name>
	<person_id>1180</person_id>
	<person_id_external>261</person_id_external>
	<personal_information>
		<action>CHANGE</action>
		<created_by>root</created_by>
		<created_on_timestamp>2014-05-14T07:20:56.000Z</created_on_timestamp>
		<end_date>9999-12-31</end_date>
		<first_name>Steve</first_name>
		<gender>M</gender>
		<last_modified_by>root</last_modified_by>
		<last_modified_on>2014-05-15T06:41:58.000Z</last_modified_on>
		<last_name>Delta</last_name>
		<last_saved_on>2014-05-15T06:41:58.824Z</last_saved_on>
		<marital_status>
			M
			<previous>S</previous>
		</marital_status>
		<start_date>2014-05-01</start_date>
	</personal_information>
</person>
```

Highlighted fields are:

- The action code for the not effectLve-dated person segment, which is not changed. Therefore, it is set to NO CHANGE.
- The action code for the effectLve-dated personal information segment, which is set to CHANGE because of the change in marital status from single (S) to married (M).
- The marital status showing the new value (M) and the previous value (S).



[<<Previous](Delta-Transmission-Query-Response)