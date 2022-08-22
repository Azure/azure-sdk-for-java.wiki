
This [Checkstyle Plugin](https://plugins.jetbrains.com/plugin/1065-checkstyle-idea) enables on-demand scanning of Java files so that they conform to our CheckStyle rules, from within IntelliJ IDEA. 

## Steps: 
1. Make sure you’ve got [Checkstyle-IDEA plugin](https://plugins.jetbrains.com/plugin/1065) (9.2.1 version). If not, install via  `File → Settings… → Plugins → Browse Repositories`.

   <img src="https://user-images.githubusercontent.com/16845631/103596404-bbfd0a80-4eb2-11eb-8a6f-9118fe059b61.png" width="750">

2. Build `sdk-build-tools-1.0.0.jar`.

   Compile the latest `sdk-build-tools-1.0.0.jar` from [here](https://github.com/Azure/azure-sdk-for-java/blob/master/eng/code-quality-reports/pom.xml).
 
   `mvn clean install -f C:\~\Java\azure-sdk-for-java\eng\code-quality-reports\pom.xml`

3. Open File > Settings > Tools > CheckStyle

    3.1. Add the path of `sdk-build-tools-1.0.0.jar` to the Third-Party Checks as below:

   <img src="https://user-images.githubusercontent.com/16845631/103596924-e26f7580-4eb3-11eb-8e1c-1062051b495d.png" width="750">

    3.2. Click "+" to add a new custom checkstyle configuration file.

    3.3. Add a description for the checkstyle configuration.

    3.4. Click "Browse" and add the checkstyle configuration file in your local folder under [eng/code-quality-reports/src/main/resources/checkstyle/checkstyle.xml](https://github.com/Azure/azure-sdk-for-java/blob/master/eng/code-quality-reports/src/main/resources/checkstyle/checkstyle.xml)

    3.5. Click Next 

      <img src="https://user-images.githubusercontent.com/16845631/103596627-329a0800-4eb3-11eb-9164-5b532ada04c9.png" height="450">

4. Add [checkstyle suppression file](https://github.com/Azure/azure-sdk-for-java/blob/master/eng/code-quality-reports/src/main/resources/checkstyle/checkstyle-suppressions.xml) path. 
   > Since the suppression file is in the same local directory enter "/". 

   <img src="https://user-images.githubusercontent.com/16845631/103596756-8147a200-4eb3-11eb-8524-73224f383ed0.png" height="450">

5. Click "Next",  you should get the following dialog. Click "Finish" to complete this setup. 

   <img src="https://user-images.githubusercontent.com/16845631/103596801-991f2600-4eb3-11eb-9793-ff3bf050a0c0.png" height="450">

6. This is the final screen of the checkstyle setup. Select the checkbox "sdk-checkstyle" and click Apply. 

   <img src="https://user-images.githubusercontent.com/16845631/103598033-7e9a7c00-4eb6-11eb-9895-68018d091349.png" width="750">

7. Verify the checkstyle results. 
   Go to a Java file, Click on "Check Current File" or "Check Module" or "Check Project" to run the custom sdk-checkstyle configuration on your project.

   <img src="https://user-images.githubusercontent.com/16845631/103597075-2c585b80-4eb4-11eb-8d90-80e323473bdd.png" width="750">