While SMRT Portal jobs can be deleted through the user interface, SMRT Cells can **only** be deleted using the command-line.  The procedure is as follows:

1.  Find the SMRT Cell(s) you wish to delete and write down the inputID.

  Execute:

```
curl -H "Accept: text/tsv" -d 'options={"rows":0,"columnNames":["inputId","sampleName"]}' http://localhost:8080/smrtportal/api/inputs/
```

```
$ curl -H "Accept: text/tsv" -d 'options={"rows":0,"columnNames":["inputId","sampleName"]}' http://localhost:8080/smrtportal/api/inputs/
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0    57      0  21268 --:--:-- --:--:-- --:--:-- 21268inputId   sampleName
78807   2kbLambda
78808   test1
78809   test2
78810   sampleX
78811   SampleY
```


   
2.  Execute the command to delete the cell.

    ```curl -u "<user>:<password>"  -X DELETE http://localhost:8080/smrtportal/api/inputs/<inputID>```

    Use smrtportal login credentials e.g. user = `administrator`.


## Delete a SMRT Cell Input for a Specific Job ###

In this example, the job number is **82641**:
```
$ curl -d 'options={"columnNames":["inputId","sampleName"]}' http://localhost:8080/smrtportal/api/jobs/82641/inputs/
{
  "page" : 1,
  "records" : 1,
  "total" : 1,
  "rows" : [ {
    "inputId" : 135328,
    "sampleName" : "2kb lambda"
  } ]
}
```
The inputID is **135328**.

Next, delete the input 135328 using the following command:

```
$ curl -X DELETE -u user:password http://localhost:8080/smrtportal/api/inputs/135328
{
  "success" : true,
  "message" : "Permanently deleted Input 135328"
}
```