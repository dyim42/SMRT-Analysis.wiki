While SMRT Portal jobs can be deleted through the user interface, SMRT Cells can **only** be deleted using the command-line.  The procedure is as follows:

1.  Find the SMRT Cell you wish to delete and write down the inputID.  Execute:

    `curl -d 'options={"columnNames":["inputId","sampleName"]}' http://localhost:8080/smrtportal/api/inputs/` 
    
    Or

     `mysql -u <user> -p<password> -D smrtportal -e"SELECT inputId from Input"`

     `mysql -u <user> -p<password> -D smrtportal -e"SELECT inputId from Input where cellId='00045755255990000150000011231150."`


    Use mysql login credentials e.g. user = `root`.

2.  Execute the command to delete the cell.
`curl -u "<user>:<password>"  -X DELETE http://localhost:8080/smrtportal/api/inputs/<inputID>`

    Use smrtportal login credentials e.g. user = `administrator`.