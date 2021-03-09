# Overview

Place content here

# Architecture
![](https://github.com/IntelliSOFT-Consulting/digital_square_notice_d_wp4/blob/master/Integrated%20Approach%20using%20Debezium.png)

# Setup process

1. Clone the openmrs-fhir-analytics from the openmrs repository.

   Use the following url “https://github.com/mozzy11/openmrs-fhir-analytics”

2. Use the commands “mvn clean install” to clean and compile the “openmrs-fhir-analytics” module. 
   * Make sure that the process is complete and without errors.
3. Download the latest version of openmrs-fhir-module from the openmrs addons. Use the following url to access the the openmrs addons 
   * https://addons.openmrs.org/show/org.openmrs.module.openmrs-fhir-module
4. Upload the openmrs-fhir-module in bahmni modules and restart the Bahmni service.  To do this follow the steps below. 
   * Uploading the module in Bahmni: This process should be done on the server, navigate to “/opt/openmrs/modules” and place your openmrs- 
     fhir-module in that location.
   * Restart your openmrs service using the command “systemctl restart openmrs.service”
   * In  your Bahmni instance navigate to the backend i.e openmrs using the “https:/yourURL/openmrs” and navigate to the Modules interface 
     under administration and check whether the module is running.
5. Enable binary replication log and set the prefix, expiration and log format.  
   * Locate your my.cnf (centos:  /etc/my.cnf) file and add the following lines. 

            server-id         = 223344
            log_bin           = mysql-bin
            expire_logs_days  = 1
            binlog_format     = row


**Note:** If you are using a remote Bahmni instance make sure that the mysql database allows remote connections and a user exists for remote 
  connections with all the read/write permissions. 
* Run the following command in your mysql instance and specify the user and the login password.

       CREATE USER 'yourdatabaseUser'@'%' IDENTIFIED BY 'yourdatabaseUserPassword'; 
       GRANT ALL PRIVILEGES ON *.* TO 'yourdatabaseUser'@'%'  WITH GRANT OPTION;
       FLUSH PRIVILEGES;

* Restart the mysql service: run  this command service mysqld restart
Make sure that you are able to login to mysql remotely with your newly created user.  You can test this using the following command:

     * mysql -u yourdatabaseUser  -p -P 3306 --protocol=TCP -h yourserverIP

Running the streaming pipeline:

     * Pass your custom parameters on the console with the following command on your streaming pipeline.
          
           mvn compile exec:java -pl streaming-binlog \
             -Dexec.args="--databaseHostName= …………  \
             --databaseUser= ………..  --databasePassword= ………. \
             --databaseSchema=openmrs \**
             --databasePort=3306 \**
             --openmrsUserName=superman --openmrsPassword=Admin123 \
             --openmrsServerUrl=https://…………….../openmrs \
             --openmrsfhirBaseEndpoint=/ws/fhir2/R4 \
             --snapshotMode=when_needed \
             --fhirSinkPath=http://localhost:8098/fhir  \
            --sinkUserName=hapi --sinkPassword=hapi"

# Testing process

* After firing the openmrs-fhir-analytics using the parameters specified above, access the HAPI FHIR server using the url “_**http://localhost:8098/fhir**_”  passed as a parameter using the ‘_**--fhirSinkPat**_h’
* On your Bahmni instance register a patient and watch out for logs in the openmrs-fhir-analytics. Also check on your HAPI-FHIR-server and 
  search for the newly registered person.


# Testing results

Place content here