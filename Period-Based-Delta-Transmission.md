# Period-Based Delta Transmission



## Retroactive Changes in Employee Central

Period-Based Delta Transmission will transmit retroactive changes; that is, changes that occur before the period being processed.  

For the ADP WFN interface, retroactive changes should be considered, but the effective date must be either today's date or the start of the pay period.  If the retroactivate record affects the employee's payroll, then a second options file with the retroactive amount will have to be sent separately.  The options file is not in the scope of this document and should be addressed in another document. 

Since the retroactive record also affects the current period, the effective date can safely be today's date and therefore it's not necessary to use the start date of the pay period.  This makes the design of the interface easier.  For the accurate calculation of the employee's pay, WFN will use the change as it affects the current pay period and then use the retro amount(s) from the options file to pay the retro.



## Changes in the Middle of the Pay Period

Since ADP WFN does not prorate any amounts that have changed in the middle of a pay period, it is safe again to use today's date as the effective date and not use the true effective date of the change.  If the interface logic is not considering the employee's current pay period, then it will not know whether the true effective date is in the middle of the period or before the period.  Therefore, attempting to transmit the true effective date may result in an error on the WFN import, particularly if the date is before the pay period.  Sending today's date as the effective date avoids the possibility of sending a date that is retroactive to the current pay period.  Again, this supports the design principle that the interface need not be concerned with the employee's current pay period.  

For changes in the middle of the pay period that affect the employee's pay and that need to be prorated, the calculation should be handled by a separate options file.  This is out of the scope of this document.



## Effective Dates

Based on the discussion of the previous two sections and since the interface will run daily, it is easier to consider every change as having an effective date of today.  That is, any changes effective prior today's date, regardless of whether the effective date is retroactive or falls within the payroll period, will be tramsitted to WFN with an effective date of today's date.



## Future Dated Records

WFN will not accept future dated records.  As such, there is nothing further to consider in the design of the CPI integration because for period-based delta transmission in the ***Compound Employee API***,  changes on future dated records of effective-dated entities are not considered as long as their validity time frame is outside of the evaluation period. 



## Enabling Period-Based Delta Transmission

Period-based delta transmission can be enabled by providing the start date and the end date of the period together with the date of the last synchronization when calling the Compound Employee API.

As is usual for delta transmission, the last synchronization date must be adjusted with every call. For the purpose of the ADP WFN interface, this date will be set to the date the interface is run and will be done daily.  

Furthermore, the periods must not overlap, so with every call another period needs to be requested. Ensure that these periods are disjunctive and starting one after the other so that there are no gaps. The length of the period is not limited; for the purposes of the ADP WFN interface, daily synchronization will be performed, using the same synchronization date as start and end date of the period.

Finally, the query parameter `queryMode` and value `delta` needs to be passed to run the API in delta transmission mode. See [Query Parameters](Query-Parameters) for details.



## End Date Handling

Since period-based delta transmission is designed for consumers that are not able to handle effective-dated entities and future changes, it ignores end dates of time slices that are outside of the given period.

Therefore, no end dates for such time slices are contained in the Compound Employee API response. Only if a time slice of an effective-dated object ends before or within the period, the end date is also part of the response.

[<<Previous](Home)