Welcome to the cms-content-service wiki!



To start using this application, you will need to change the YML in all three files as the EC2s that the application uses are not going to be running after our group's demonstration. You can change the YML configuration for the microservices to localhost and it should run fine.

The CMSforce YML contains out-dated RDS information. The RDS will be deleted after our presentation and it will need to be repopulated. If you start an RDS and use Oracle SQL, our SQL script included in this repository should work fine and populate the table. You will need to change the CMSforce YML To include this new RDS's information. 

Another thing to change would be the location of the logging file. The logging file is currently set to be placed somewhere specific to the EC2 the application is hosted on. This will need to be changed in order to get any logging for your use. 
Also, make sure to change the location of the logging in the logging utility file inside of the application.

Currently, Spring Data handles SQL Exceptions for us so the exception logging aspect isn't much use. You can also improve upon the Content creation logging aspect. 