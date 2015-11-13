# Application Server Data Source Registration
## Microsoft Windows
### Command Prompt
    cd C:\dev\tools\wildfly-8.2.0.Final\bin>
    set JAVA_HOME=C:\Program Files\Java\jdk1.8.0_25  
    jboss-cli.bat

### Inside WildFly CLI...
    module add --name=org.postgresql-9.4-1204.jdbc4 --resources=C:\dev\tools\postgresql-9.4-1204.jdbc4.jar --dependencies=javax.api,javax.transaction.api
    connect
    /subsystem=datasources/jdbc-driver=postgresql-9.4-1204.jdbc4:add(driver-name="postgresql-9.4-1204.jdbc4",driver-module-name="org.postgresql-9.4-1204.jdbc4",driver-class-name=org.postgresql.Driver)
    data-source add --jndi-name=java:jboss/datasources/WBCP_DS --name=WBCP_DS --connection-url=jdbc:postgresql://localhost:5432/WBCP --driver-name=postgresql-9.4-1204.jdbc4 --user-name=wbcp --password=test
    




