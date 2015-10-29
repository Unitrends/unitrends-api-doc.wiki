# /jobs

List jobs of various types and options.  Allows users to suspend, resume, and cancel active jobs, and to get job history.  Jobs may be filtered by sub-types of backup, replication, archiving, and restore.

## Resource URL

https://{applianceaddress}/api/jobs

## Related Resources

None.

## Methods

The following methods are supported for the /jobs resource:

[(GET)/jobs/active](get_jobs_active)

[(GET)/jobs/active/{type}](get_jobs_active)

[(GET)/jobs/history](get_jobs_history)

[(PUT)/jobs/suspend/{id}](put_jobs_suspend_resume)

[(PUT)/jobs/resume/{id}](put_jobs_suspend_resume)

[(GET)/jobs/system](get_jobs_system)

[(DELETE)/jobs/{id}/?sid={sid}](delete_jobs_cancel)

## Response
