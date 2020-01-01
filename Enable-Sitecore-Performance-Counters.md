Performance counters may not show in the log files after installing Sitecore. 
To understand what is the issue, you can Open Sitecore Logs files with the Log Analyzer tool and check warnings about Performance counters. Sitecore generates a warning message about why it cannot access performance counters. You can then refer to the following article which describes common issues and their solutions: https://kb.sitecore.net/articles/404548

Here are some steps I took before being able to see performance counter entires in Sitecore logs:

1. Changed the IIS application pool identity of my application from "ApplicationPoolIdentity" to "Network Service" as ApplicationPoolIdentity creates a virtual user which does not have access to "performance monitor users" and "performance log users" group. 

2. Open "Computer management" > "Local Users and Groups" > "Groups" >  and  Now 'Add' the application pool user account (in my case:Network Service) to "Performance Monitor Uses" and "Performance Log Users" groups.

3. Reload performance counters:

1. Start command prompt (CMD) as adminstartor.
2. Run "unlodctr .NETFramework"
3. Run "run "lodctr %WINDIR%\INF\.NETFramework\CORPerfMonSymbols.ini"
4. Restart the server. 

