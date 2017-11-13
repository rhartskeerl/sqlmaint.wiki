# Sql Maintenance Wiki

This Wiki will show several examples on how to run this script in larger environments. For example how to run the script as a SQL Agent Job or how to get the list of servers from a Central Management Server.

The examples use a group Managed Service Account. The group Managed Service Account can be assigned to several computers and can be used as runas account in Windows Task Scheduler or as a credential and proxy account in the SQL Agent.

The following steps describe how to create a group Managed Service Account and grant a computer or group permissions to use it. More information on group managed service accounts can be found here: [Getting started with group managed service accounts](https://docs.microsoft.com/en-us/windows-server/security/group-managed-service-accounts/getting-started-with-group-managed-service-accounts).

**Step 1** Create the key

`Add-KDSRootKey –EffectiveImmediately`

**Step 2** Create the Managed Service Account

`New-ADServiceAccount -name SqlAutomation -DNSHostName sqlautomation.corp.contoso.com -PrincipalsAllowedToRetrieveManagedPassword mgmt-01$`

In the first step the Key Distribution Service key is created. This is needed to generate the passwords for the group Managed Service Accounts. It will take 10 hours before the key can be used. More information on the key and how to create it in test environments can be found here: [Create the Key Distribution Services KDS Root Key](http://go.microsoft.com/fwlink/?LinkId=253584)

In the second step the actual account is created. By default this is a group Managed Service Account. The parameter `-PrincipalsAllowedToRetrieveManagedPassword` holds one or several objects that can use this account. This can be a single computer, multiple computers or a group. Be aware that when you assign it to a group the target computer needs to be rebooted to pick up the group membership change. In this example the account **SqlAutomation** is created and the computer **mgmt-01** is able to retrieve the password.

## Examples

* [Using the SQL Agent to schedule the PowerShell script for a single server](using-sql-agent)
* [Using the Windows Task scheduler to schedule the script for a group of servers](using-scheduled-tasks)

## Security

At the moment the permissions required are not fully worked out and it is recommended to use an account that has SYSADMIN privileges. All the examples use the SqlAutomation gMSA created earlier. The following T-SQL snippet will create the user and grant the appropiate permissions.

```
CREATE LOGIN [CONTOSO\SqlAutomation$] FROM WINDOWS
GO

ALTER SERVER ROLE [sysadmin] ADD MEMBER [CONTOSO\SqlAutomation$]
GO
```

The next table is a list of all system views and commands this script uses.

| Object | Context | Database |
| --- | --- | --- |
| sys.databases | General | master |
| sys.database_recovery_status | General | master |
| sys.dm_hadr_database_replica_states | General | master |
| sys.availability_groups | General | master |
| sys.dm_hadr_availability_group_states | General | master |
| sys.partitions | Indexes | *target* |
| sys.dm_db_index_physical_stats | Indexes | *target* |
| sys.indexes | Indexes | *target* |
| sys.objects | Indexes, Statistics | *target* |
| sys.schemas | Indexes, Statistics | *target* |
| sys.index_columns | Indexes | *target* |
| sys.columns | Indexes | *target* |
| sys.stats | Statistics | *target* |
| sys.dm_db_partition_stats | Statistics | *target* |
| sys.dm_db_stats_properties | Statistcs | *target* |
| ALTER INDEX | Indexes | *target* |
| UPDATE STATISTICS | Statistics | *target* |
| DBCC CHECKDB | Consistency | *target* |
| BACKUP DATABASE | Backup | master |
| BACKUP LOG | Backup | master |
