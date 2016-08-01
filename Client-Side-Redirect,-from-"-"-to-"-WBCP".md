# WildFly 10
1. Inside $WILDFLY_HOME directory create a new directory called wbcp-welcome-content
2. Inside $WILDFLY_HOME/wbcp-welcome-content create a new index.html file, with content similar to this...

        
        <!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">
        <html>
          <head>
            <meta http-equiv="refresh" content="0;https://wb.gpi.it/WBCP/">
          </head>
        </html>

3. Configure WildFly (standalone.xml) as follows:

    
        <subsystem xmlns="urn:jboss:domain:undertow:3.0">
          <buffer-cache name="default"/>
          <server name="default-server">
            <http-listener name="default" socket-binding="http" redirect-socket="https"/>
            <host name="default-host" alias="localhost">
              <location name="/" handler="wbcp-welcome-content"/>
              <filter-ref name="server-header"/>
              <filter-ref name="x-powered-by-header"/>
            </host>
          </server>
          <servlet-container name="default">
            <jsp-config/>
            <websockets/>
          </servlet-container>
          <handlers>
            <file name="welcome-content" path="${jboss.home.dir}/welcome-content"/>
            <file name="wbcp-welcome-content" path="${jboss.home.dir}/wbcp-welcome-content"/>
          </handlers>

