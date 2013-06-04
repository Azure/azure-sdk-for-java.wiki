1.
Install Pre-requisites  



1,1 install  latest Java SDK (e.g. 1.7) at http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html 


and add env variable for the Java SDK , like  JAVA_HOME=C:\Program Files\Java\jdk1.7.0_09\ 


1.2 Install Eclipse IDE for Java EE Developer, at http://www.eclipse.org/downloads/ (need to download and extract zip files) 


1.3 Install and add env variable for Maven on Windows, as instruction from http://www.mkyong.com/maven/how-to-install-maven-in-windows/ 


           1.4 Install Maven Eclipse Integration  from Eclipse Market Place 


start Eclipse, go to Help-eclipse marketplace, search "maven integration for eclipse" and install the  "maven integration for Eclipse"   


           1.5 Remove 128 bit encryption key limitation.   



Download Java Cryptography Extension (JCE) Unlimited Strength Jurisdiction Policy Files 7.   


http://www.oracle.com/technetwork/java/javase/downloads/jce-7-download-432124.html  


Unzip the file and copy all the files to JRE/lib/security directory to replace the existed files (do this for all /JRE/lib/security/ folders on the machine) 


1.6 install Git for Window from here http://git-scm.com/downloads 


 
2.
get Azure SDK for Java via Git 



2.1 create test folder and from the test folder, launch Git Bash, type the following command  


git clone git://github.com/WindowsAzure/azure-sdk-for-java.git 


cd ./azure-sdk-for-java/microsoft-azure-api/ 


2.2 then type command for the branch you like to run (below is for dev branch here, if run on master branch, no need to run "git checkout dev" cmd below, default is master branch) 


                      git checkout dev  


 
3.
run test in Eclipse 



3.1 launch Eclipse from admin cmd prompt  at where the eclipse installed, 


3.2 from Eclipse - File - Import, select maven - Existing Maven Project, click Next,  


3.3. Browse to Azure SDK for Java folder created from step above (e.g. c:\test\azure-sdk-for-java\microsoft-azure-api\), make sure the checkbox under projects is checked (if not, click the Advanced arrow, and type in new profiles and name template, then check the checkbox above), click Next, Click Finish. 


3.4 close Eclipse. 


 
4.
run the env setup for Azure account 



Setup the Windows Azure Account   


Login https://windows.azure.com with your own credential.   


Create a storage account,   


Create a Service Bus, account.   


create a media service account,  


In  order to run the unit test, you will need to setup the following  environment variables. Please create new account for each machine that  is running the unit test to avoid unit tests from different machine to  confront each other.   


set JAVA_OPTS="-Dhttp.proxyHost=localhost -Dhttp.proxyPort=8888"  


set blob.accountName=azuresdkdev  


set blob.accountKey=lhURaXGhNOOV8Tq0PSaxsn7pxjh7Y3WfUVaDqRdyHjkQNXqUqbZb4M46sn18EBw7KKiCSf821eaTlMrbJY1szg==  


set blob.uri=http://azuresdkdev.blob.core.windows.net  


set queue.accountName=azuresdkdev  


set queue.accountKey=lhURaXGhNOOV8Tq0PSaxsn7pxjh7Y3WfUVaDqRdyHjkQNXqUqbZb4M46sn18EBw7KKiCSf821eaTlMrbJY1szg==  


set queue.uri=http://azuresdkdev.queue.core.windows.net  


set table.accountName=azuresdkdev  


set table.accountKey=lhURaXGhNOOV8Tq0PSaxsn7pxjh7Y3WfUVaDqRdyHjkQNXqUqbZb4M46sn18EBw7KKiCSf821eaTlMrbJY1szg==  


set table.uri=http://azuresdkdev.table.core.windows.net  


set serviceBus.uri=https://javasdksb2.servicebus.windows.net/  


set serviceBus.wrap.uri=https://javasdksb2-sb.accesscontrol.windows.net/WRAPv0.9  


set serviceBus.wrap.name=owner  


set serviceBus.wrap.password=IxZSJvtYItrIHJIBuCzlqjbdG56xEJWDkZZ9qOoi/Sk=  


set serviceBus.connection.string=<connection string from portal>  


set media.uri=https://wamsbluclus001rest-hs.cloudapp.net/  


set media.oauth.uri=https://wamsprodglobal001acs.accesscontrol.windows.net/v2/OAuth2-13  


set media.oauth.client.id=gongchen2  


set media.oauth.client.secret=DLcdyfSvllFFoO19k3NoDGgFaQ3Z08iD1nyFPQmZ47k=  


set media.oauth.scope=urn:WindowsAzureMediaServices  


 
5.
run unit test 



relaunch the Eclipse.exe from the same admin console where the env setup done. 


make sure the java project can be build without errors 


to run all the JUnit test,  


right click src/test/java  and pick  Run As - JUnit Test, 


to run one of the Unit test,  


right click thecomponet you want to run  under src/test/java  and pick  Run As - JUnit Test, 


the status of pass or fail will show in the JUnit console (green is pass, red is fail)
