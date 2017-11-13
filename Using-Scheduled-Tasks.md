# Scheduled Tasks

This section describes how to use Task Scheduler to schedule a PowerShell script to perform maintenance.

In the example a PowerShell script is created as a wrapper to get a list of servers to perform the backup on. This script is running from a central location. In this scenario it is recommended to use a file share accessible by all servers. The script creates the folders. For this the account needs permissions on the file share. In this example the SqlAutomation group Managed Service Account is used.

> The account you use to run the scheduled task, SqlAutomation in this example needs LogOnAsABatchJob permissions.

## Step 1 - Create the PowerShell script wrapper

In this script a connection is made to a Central Management Server (sql-04\sql1) and the set is filtered to retrieve only the servers that are part of group DC1. You can adjust this query to your needs. The result is stored in **$serverList**. Using a foreach loop a job is created for every server specifying the Sql-Maintenance script with the desired parameters. The servername is dynamically added.

Finally the script waits for the jobs to finish. The jobs run in the background and if this final step is not included the jobs will not run at all because the script will terminate.

```
$centralManagementServer = 'sql-04\sql1'
$query = 'SELECT 
	sg.name AS group_name, 
	rs.server_name
FROM 
	msdb.dbo.sysmanagement_shared_registered_servers rs
INNER JOIN
	msdb.dbo.sysmanagement_shared_server_groups sg
ON
	rs.server_group_id = sg.server_group_id
WHERE
    sg.name = 'DC1'
ORDER BY
	group_name, server_name'

$connection = New-Object System.Data.SqlClient.SqlConnection("Data Source=$centralManagementServer;Integrated Security=true;Initial Catalog=master")
$command = New-Object System.Data.SqlClient.SqlCommand($query, $connection)
$serverList = New-Object System.Data.DataTable
$connection.Open()
$serverList.Load($command.ExecuteReader())
$connection.Close()

Foreach($server in $serverList)
{
    Start-Job -Name "Backup-$($server.server_name)" -ScriptBlock { param([string]$server) C:\install\Sql-Maintenance.ps1 -SqlServer $server -BackupDatabases -BackupPath \\mgmt-01\backup -BackupType Full -Verbose } -ArgumentList $server.server_name
}
$runningJobs = Get-Job -State Running
while($runningJobs.Count -gt 0)
{
    Start-Sleep -Seconds 1
    $runningJobs = Get-Job -State Running
}
```

Save this as a PowerShell script and store it in a folder. In this example it is stored in C:\install alongside the Sql-Maintenance script.

## Step 2 - Create the scheduled task

Run the following PowerShell commands from an elevated prompt to schedule the script. In this example it runs daily at 2am.

```
$action = New-ScheduledTaskAction -Execute "powershell.exe" -Argument "C:\install\BackupDatabases.ps1"
$trigger = New-ScheduledTaskTrigger -At 02:00 -Daily
$principal = New-ScheduledTaskPrincipal -UserID contoso\sqlautomation$ -LogonType Password
Register-ScheduledTask BackupSqlDatabases -TaskPath "\SQL Server Jobs" –Action $action –Trigger $trigger –Principal $principal
```

> Be aware that it is not possible to use a group Managed Service Account for a scheduled task through the interface.