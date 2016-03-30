Welcome to the Simple Financial Planner wiki!
</p><p>
Demo: http://rickdonalson-financialplanner.azurewebsites.net/<br/>
Login:  Tom.Jones@me.com<br/>
Pswrd:  Abc123*
</p><p>
**Operation is simple:**
</p><p>
1. Register using your email, Facebook or Twitter.
</p><p>
2. Once logged in go to the Item Detail section and add your credits (Income sources: paychecks, tax refunds, etc.) and the Period of Occurrence.  Be sure to enter the amounts you get after taxes are taken out (take-home pay).
</p><p>
Then do the same with your debits (Bills, mortgage, car payment, etc).  Enter debit amounts in positive values, the program will take of the subtracting.
</p><p>
Then enter your starting Balance. 
</p><p>
3. Then go to the Display Section.  With either the Timeline or the Ledger Display & Export enter a time frame and click enter.  With Ledger Display & Export you can export your data to Excel.
</p><p>
**Setup:**
</p><p>
Connection strings are created dynamically using parameters setup in the Resources folders of the FinancialPlanner ".Data" and ".Web" projects. Utils.cs in ".Data" and ConnectionHelopers.cs in ".Web" handle string construction.
</p><p>
By default this application is setup to use the local database (FinancialPlannerLocalDb.mdf) in the App_Data folder in the "*.Web" project. However, you can set up the FinancialPlanner database in either an instance of SQL Server or on Azure
</p><p>
To do this create a database called FinancialPlanner and run the scripts in the Database Scripts folder. Then go into the Resources file in the "FinancialPlanner.Web" project and set the "CONN_DIRECTION" to one of these settings: 1 - Azure (your Azure datatbase) or 2 - Server (A network or local server database). By default the value is 3 for the local db in the App_Data folder.
</p><p>
The local db in App_Data doesn't require a login or password, but for a Network or Local instance of SQL Server there are properties for the server name, database name (just use FinancialPlanner), login and password. Same process applies to Azure.
</p><p>
If you want to setup the alternative methods of registering and authentication with Twitter and Facebook then setup accounts with them and add the Logins, Passwords, AppIDs, AppSecrets, etc. to the Resources Parameters in the "*.Web" project.
</p><p>
<hr/>
</p><p>
### **Points of interest for Employers:**
</p><p>
_**FinancialPlanner.Infrastructure -**_ 
</p><p>
_Domains & Repositories:_
https://github.com/rdonalson/FinancialPlanner/tree/master/FinancialPlanner.Infrastructure/Domain/ItemDetail 
</p><p>
_**FinancialPlanner.Web –**_
</p><p>
_Common JS:_
https://github.com/rdonalson/FinancialPlanner/blob/master/FinancialPlanner.Web/Scripts/common/common.js 
</p><p>
_Custom Flot jQuery Plugin:_
https://github.com/rdonalson/FinancialPlanner/blob/master/FinancialPlanner.Web/Scripts/flot/jquery.flot.fp-time.js 
</p><p>
_**Display Section -**_
</p><p>
_Timeline Chart:_
https://github.com/rdonalson/FinancialPlanner/blob/master/FinancialPlanner.Web/Areas/Display/Controllers/TimelineController.cs 
https://github.com/rdonalson/FinancialPlanner/blob/master/FinancialPlanner.Web/Scripts/codebehind/views/Timeline/Index.js 
https://github.com/rdonalson/FinancialPlanner/blob/master/FinancialPlanner.Web/Areas/Display/Views/Timeline/Index.cshtml
https://github.com/rdonalson/FinancialPlanner/blob/master/FinancialPlanner.Web/Areas/Display/Views/Timeline/_TimelineChart.cshtml 
</p><p>
_Ledger Readout:_
https://github.com/rdonalson/FinancialPlanner/blob/master/FinancialPlanner.Web/Areas/Display/Controllers/LedgerController.cs 
https://github.com/rdonalson/FinancialPlanner/blob/master/FinancialPlanner.Web/Areas/Display/Views/Ledger/Index.cshtml 
https://github.com/rdonalson/FinancialPlanner/blob/master/FinancialPlanner.Web/Areas/Display/Views/Ledger/_LedgerReadout.cshtml 
</p><p>
_Ledger & Timeline Procedure:_
https://github.com/rdonalson/FinancialPlanner/blob/master/Database%20Scripts/Ledger/Script%20spCreateLedgerReadout.sql 
</p><p>
_**ItemDetail Section -**_ 
</p><p> 
_Typical for Credits and Debit editing (Two years older and a little less sophisticated)_
https://github.com/rdonalson/FinancialPlanner/blob/master/FinancialPlanner.Web/Areas/ItemDetail/Controllers/CreditsController.cs 
https://github.com/rdonalson/FinancialPlanner/blob/master/FinancialPlanner.Web/Areas/ItemDetail/Views/Credits/Edit.cshtml 
https://github.com/rdonalson/FinancialPlanner/blob/master/FinancialPlanner.Web/Areas/ItemDetail/Views/Shared/_EditForm.cshtml 
</p><p>