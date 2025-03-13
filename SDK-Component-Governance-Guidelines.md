It is the responsibility of the SDK owner to ensure that the components they uses do not expose vulnerabilities through the SDK.

Taking dependency on components with known vulnerabilities will result in vulnerability reports against the SDK.
SDK owners will need to ensure that they keep dependencies updated and monitor the CVE reports against their SDK **and** their dependencies.

## Assessing Vulnerability Status

The best way to check the status of the SDK is by using the [OWASP Dependency-Check](https://owasp.org/www-project-dependency-check/), which checks the National Vulnerability Database (NVD) for reported and assessed vulnerabilities. The Azure-SDK-for-Java uses the [OWASP Maven Dependency-Check plugin](https://jeremylong.github.io/DependencyCheck/dependency-check-maven/plugin-info.html) to assess that status of it's libraries.

## Checking a Library

To check a library, run the command `mvn dependency-check:check` from the project directory. e.g.:

`C:<repo_path>\azure-sdk-for-java\sdk\tables\azure-data-tables> mvn dependency-check:check`

After the command completes, a `dependency-check-report.html` will be generated within the `target` directory of the library.
The report will contain the 

![image](https://github.com/user-attachments/assets/95321f86-061b-457d-823e-d13f9c3f3a47)


_Note: It is important to understand that the first time this task is executed it may take 20 minutes or more as it downloads and processes the data from the National Vulnerability Database (NVD) hosted by NIST._

### NVD API Key

While the plugin can be run without any API key, the database download is substantially longer. It is recommended that you [request an API Key from NVD](https://nvd.nist.gov/developers/request-an-api-key). Once you've obtained your API key you can pass it into the command using the `-dnvdApiKey=<your_key>` flag. It is recommended that your store your API Key as a local environment variable for future use. Do not add your API Key to the library pom file as API keys are not allowed within the repository.