# SQL Agent

This section describes how to use the SQL Agent to run the script on the local server. In this scenario you can use local paths for the backups. Also make sure you grant permissions to the account you use as a proxy account. In this example the account is SqlAutomation.

## Step 1 - Create the Credential and proxy

The following T-SQL snippet creates the credential that is mapped to the SqlAutomation account.

```
CREATE CREDENTIAL AutomationCredential WITH IDENTITY = 'CONTOSO\SqlAutomation$';
GO
USE msdb
GO
EXEC dbo.sp_add_proxy
    @proxy_name = 'AutomationProxy',
    @enabled = 1,
    @description = 'Maintenance tasks on server.',
    @credential_name = 'AutomationCredential' ;
GO
```

## Step 2 - Create the SQL Agent job

The following T-SQL snippet creates the SQL Agent job. It runs the script from C:\install and is scheduled to run daily at 2am.

```
USE [msdb]
GO

BEGIN TRANSACTION
DECLARE @ReturnCode INT
SELECT @ReturnCode = 0

IF NOT EXISTS (SELECT name FROM msdb.dbo.syscategories WHERE name=N'[Uncategorized (Local)]' AND category_class=1)
BEGIN
EXEC @ReturnCode = msdb.dbo.sp_add_category @class=N'JOB', @type=N'LOCAL', @name=N'[Uncategorized (Local)]'
IF (@@ERROR <> 0 OR @ReturnCode <> 0) GOTO QuitWithRollback

END

DECLARE @jobId BINARY(16)
EXEC @ReturnCode =  msdb.dbo.sp_add_job @job_name=N'Backup Databases', 
		@enabled=1, 
		@notify_level_eventlog=0, 
		@notify_level_email=0, 
		@notify_level_netsend=0, 
		@notify_level_page=0, 
		@delete_level=0, 
		@description=N'No description available.', 
		@category_name=N'[Uncategorized (Local)]', 
		@owner_login_name=N'sa', @job_id = @jobId OUTPUT
IF (@@ERROR <> 0 OR @ReturnCode <> 0) GOTO QuitWithRollback

EXEC @ReturnCode = msdb.dbo.sp_add_jobstep @job_id=@jobId, @step_name=N'Backup', 
		@step_id=1, 
		@cmdexec_success_code=0, 
		@on_success_action=1, 
		@on_success_step_id=0, 
		@on_fail_action=2, 
		@on_fail_step_id=0, 
		@retry_attempts=0, 
		@retry_interval=0, 
		@os_run_priority=0, @subsystem=N'CmdExec', 
		@command=N'PowerShell.exe C:\install\Sql-Maintenance.ps1 -SqlServer $(ESCAPE_NONE(SRVR)) -BackupDatabases -BackupPath \\mgmt-01\backup -BackupType Full', 
		@flags=0, 
		@proxy_name=N'PsPrxy'
IF (@@ERROR <> 0 OR @ReturnCode <> 0) GOTO QuitWithRollback
EXEC @ReturnCode = msdb.dbo.sp_update_job @job_id = @jobId, @start_step_id = 1
IF (@@ERROR <> 0 OR @ReturnCode <> 0) GOTO QuitWithRollback
EXEC @ReturnCode = msdb.dbo.sp_add_jobschedule @job_id=@jobId, @name=N'Weekly', 
		@enabled=1, 
		@freq_type=8, 
		@freq_interval=9, 
		@freq_subday_type=1, 
		@freq_subday_interval=0, 
		@freq_relative_interval=0, 
		@freq_recurrence_factor=1, 
		@active_start_date=20171106, 
		@active_end_date=99991231, 
		@active_start_time=020000, 
		@active_end_time=235959, 
		@schedule_uid=N'47d25376-552f-4ec7-80de-260598407bc3'
IF (@@ERROR <> 0 OR @ReturnCode <> 0) GOTO QuitWithRollback
EXEC @ReturnCode = msdb.dbo.sp_add_jobserver @job_id = @jobId, @server_name = N'(local)'
IF (@@ERROR <> 0 OR @ReturnCode <> 0) GOTO QuitWithRollback
COMMIT TRANSACTION
GOTO EndSave
QuitWithRollback:
    IF (@@TRANCOUNT > 0) ROLLBACK TRANSACTION
EndSave:
GO
```
