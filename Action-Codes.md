# Action Codes

Action codes are returned with the response XML payload to denote if there is NO CHANGE, INSERT, CHANGE, or DELETE.  For example,

```xml
<employment_information>
	<action>NO CHANGE</action>
	...
	<job_information>
		<action>CHANGE</action>
		...
		<end_date>9999-12-31</end_date>
		...
		<start_date>2014-05-01</start_date>
	</job_information>
<employment_information>
```



## Supported Action Codes


| Action Code | Description                                                  |
| ----------- | ------------------------------------------------------------ |
| INSERT      | An INSERT is communicated if a new record is created. For example, when an employee is hired, all segments are re­turned with action code INSERT. |
| CHANGE      | CHANGE is sent if an existing record has been modified. For example, the amount of a bonus has been adjusted. |
| DELETE      | DELETE means that a record has been deleted completely (for example, direct deposit information has been removed). |
| NO CHANGE   | NO CHANGE indicates that there were no relevant changes on the exposed attributes of the segment since the last repli­cation. In case a segment is effective dated, several instan­ces of this segment might be in the response and each can have a different action code. In cases where one instance has the action code NO CHANGE, this means that in the timeframe of this instance no differences exist compared to the data status at the last replication. |

 

The action codes are applied to effective-dated segments (like `personal_information`) as well as to non effective-dated entities (such as `national_id_card`). In case of effective-dated segments, the consumer should be aware that the action code does not always resemble the action that has been performed on the UI.

 

[<<Previous](Delta-Transmission-Query-Response)









