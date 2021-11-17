# Deployment procedure
1. Update the version number of the JMTS in the source code, namely the POM file. For example 3.16.1 to 3.16.2. Build the system with Maven. Push the code to GitHub.
2. Create a new release with a unique tag e.g. v3.16.2.
3. Upload the WAR file for the new release e.g. job-management-tracking-system-3.16.2.war.
4. Download and deploy the WAR file in the application server e.g. Glassfish.
5. Update the system option "JMTSVersion" with the new version e.g. v3.16.2.
6. Test and verify new updated or added features.


