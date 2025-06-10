# Deployment procedure

## Update the version number of the JMTS in the source code, namely the POM file. For example 3.16.1 to 3.16.2. Build the system with Maven. Push the code to GitHub.
## Create a new release with a unique tag e.g. v3.16.2.
## Upload the WAR file for the new release e.g. job-management-tracking-system-3.16.2.war.
## Download and deploy the WAR file in the application server e.g. Glassfish.
## Update the system option "JMTSVersion" with the new version e.g. 3.16.2.
## Test and verify newly updated or added features.