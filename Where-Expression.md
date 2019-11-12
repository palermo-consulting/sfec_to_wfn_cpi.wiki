# Where Expression

| Select  Parameter      | Remark                                                       | Operators |
| ---------------------- | ------------------------------------------------------------ | --------- |
| LAST_MODIFIED_ON       | Mandatory parameter. Returns all  employees, for which any employee data has changed since this date and time.  The date can only go back as far as 3 months.   This can be set in the parameter configuration be the user. Otherwise, it checks a variable stored in  memory for the value and if that value is null then it uses today's date. | >         |
| fromDate...toDate      | Mandatory parameter for  period-based delta transmission. Selects employees that have changes  effective within the given period. Additionally, the period is applied as  filter to all effective dated segments, so that only time slices are returned  that intersect with the given period. This select parameter needs to be  combined with the you can further restrict the set of selected employees  either by specifying an open period, by using only one of the parameters or  by using both parameters to determine a fixed time range.last_modified_on  select parameter. This will be  hard-coded as today's date. | =         |
| person_id_external     | Can we set by config and  dynamically added to query string. If this parameter is set in configuration,  then the folowing parameters are ignored. | IN        |
| company                | Can we set by config and  dynamically added to query string. | IN        |
| business_unit          | Can we set by config and  dynamically added to query string. | IN        |
| pay_group              | Can we set by config and  dynamically added to query string. | IN        |
| company_territory_code | Can we set by config and  dynamically added to query string. | IN        |
| division               | Can we set by config and  dynamically added to query string. | IN        |
| location               | Can we set by config and  dynamically added to query string. | IN        |
| employee_class         | Can we set by config and  dynamically added to query string. | IN        |



[<<Previous](Delta-Transmission-Query-Request)

