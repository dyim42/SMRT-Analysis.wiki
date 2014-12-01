### Option 1: You have another user account with administrator privileges, and you know the password for that user account: 

  1.  Login to SMRT Portal with the user account with the role of administrator.
  2.  Go to **Admin -> Manage Users**.
  3.  Select the administrator user.
  4.  Reset the administrator user's password.
  5.  A temporary password will be emailed to the administrator user's email address.
  6.  Click the link in the email to login and change the password.

### Option 2: If you have other user accounts, but none have administrator privileges, you will need a mysql login: 

  1. Login to mysql as root or using the smrtportal account. The password for smrtportal user is stored in
    `$SMRT_ROOT/current/redist/tomcat/webapps/smrtportal/WEB-INF/classesMETA-INF/persistence.xml` 
     where SMRT_ROOT is the root of SMRT Analysis installation.
  2. Set the role of a user account to "administrator":

    ```
    USE smrtportal; 
    UPDATE User SET role = 'administrator' WHERE name = '[the_user_name]'; 
    ```

  3. Follow the instructions above to reset the administrator password.


###Option 3: If you only have one administrator account: 

  1. Login to mysql as root.
  2. Delete the administrator user: 
    ```
    USE smrtportal;
    DELETE FROM User WHERE name = 'administrator';
    ``` 
  3. Launch SMRT Portal.
  4. Register with the user name "administrator" and specify a password.