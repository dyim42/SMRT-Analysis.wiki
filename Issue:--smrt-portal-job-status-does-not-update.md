SMRT Portal jobs are updated using a web services call.  If the job fails to update it may appear to be "stuck in filtering" on SMRT Portal.  

First check that the web services are alive by executing `curl http://<hostname>:<port>/smrtportal/api`.  You should get the following response: 
```
{
  "success" : true,
  "message" : "Web services are alive"
}
```

Try this command from the head node as well as any child nodes.  Most update issues are due to hostname mapping problems.  i.e. the child node does not recognize the head node by the hostname.  


You can verify the true status of your job by executing `curl http://<hostname>:<port>/smrtportal/api/jobs/<job_id>/status`.  You should get the following response:
```
{
  "jobStatusId" : 1856353,
  "jobId" : 56632,
  "code" : "Completed",
  "jobStage" : null,
  "moduleName" : null,
  "percentComplete" : 100,
  "message" : "Successfully completed smrtpipe job",
  "name" : null,
  "whenCreated" : "2013-03-04T13:03:46-0800",
  "whenModified" : "2013-03-04T13:03:46-0800",
  "modifiedBy" : null,
  "createdBy" : "smrtpipe",
  "description" : null
}
```


curl -u administrator:pacbio -d 'progress={"code":"Failed"}' http://<hostname>:8080/smrtportal/api/jobs/<job_id>/status

{

  "success" : true,

  "message" : "Job status updated"
}
 

The job appears to be stuck in filtering, mapping, or consensus
This idicates a failure for SMRT Pipe to communicate the status to the remote client running the SMRT Portal webapp.  Please follow the steps below to troubleshoot.  A quick manual workaround will also do the trick.