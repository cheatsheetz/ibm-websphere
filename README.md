# IBM WebSphere Enterprise Platform Cheat Sheet

Comprehensive guide for IBM WebSphere Application Server configuration, deployment, monitoring, clustering, and performance tuning in enterprise environments.

---

## Table of Contents
- [WebSphere Configuration](#websphere-configuration)
- [Application Deployment](#application-deployment)
- [Clustering & High Availability](#clustering--high-availability)
- [Security Configuration](#security-configuration)
- [Performance Tuning](#performance-tuning)
- [Monitoring & Diagnostics](#monitoring--diagnostics)
- [JVM Management](#jvm-management)
- [Database Connectivity](#database-connectivity)
- [Message Queue Integration](#message-queue-integration)
- [Troubleshooting](#troubleshooting)

---

## WebSphere Configuration

### Server Profile Management
```bash
# Create application server profile
/opt/IBM/WebSphere/AppServer/bin/manageprofiles.sh -create \
  -profileName AppSrv01 \
  -profilePath /opt/IBM/WebSphere/AppServer/profiles/AppSrv01 \
  -templatePath /opt/IBM/WebSphere/AppServer/profileTemplates/default \
  -serverName server1 \
  -cellName Cell01 \
  -nodeName Node01 \
  -hostName server.company.com \
  -enableAdminSecurity true \
  -adminUserName wasadmin \
  -adminPassword SecurePass123

# Create deployment manager profile
/opt/IBM/WebSphere/AppServer/bin/manageprofiles.sh -create \
  -profileName Dmgr01 \
  -profilePath /opt/IBM/WebSphere/AppServer/profiles/Dmgr01 \
  -templatePath /opt/IBM/WebSphere/AppServer/profileTemplates/management \
  -serverName dmgr \
  -cellName Cell01 \
  -nodeName CellManager01 \
  -hostName dmgr.company.com \
  -enableAdminSecurity true \
  -adminUserName wasadmin \
  -adminPassword SecurePass123

# List profiles
/opt/IBM/WebSphere/AppServer/bin/manageprofiles.sh -listProfiles

# Delete profile
/opt/IBM/WebSphere/AppServer/bin/manageprofiles.sh -delete -profileName AppSrv01
```

### Server Management
| Command | Description | Example |
|---------|-------------|---------|
| `startServer.sh` | Start application server | `./startServer.sh server1` |
| `stopServer.sh` | Stop application server | `./stopServer.sh server1 -username wasadmin -password SecurePass123` |
| `startManager.sh` | Start deployment manager | `./startManager.sh` |
| `stopManager.sh` | Stop deployment manager | `./stopManager.sh -username wasadmin -password SecurePass123` |

### WSADMIN Scripting
```python
# Connect to WebSphere
wsadmin -lang jython -conntype SOAP -host server.company.com -port 8879 -user wasadmin -password SecurePass123

# Basic WSADMIN commands
# List all applications
apps = AdminApp.list()
print apps

# Get application information
appInfo = AdminApp.view('MyApp')
print appInfo

# List data sources
dataSources = AdminConfig.list('DataSource')
print dataSources

# Create data source
dsTemplate = AdminConfig.listTemplates('DataSource', 'DB2 Universal JDBC Driver DataSource')
ds1 = AdminConfig.createUsingTemplate('DataSource', 
    AdminConfig.getid('/Node:Node01/Server:server1/'),
    dsTemplate,
    [['name', 'MyDataSource'],
     ['jndiName', 'jdbc/MyDataSource'],
     ['description', 'Production database connection']])

# Configure data source properties
AdminConfig.modify(ds1, [['connectionTimeout', '30'],
                         ['maxConnections', '50'],
                         ['minConnections', '5']])

# Save configuration
AdminConfig.save()

# Synchronize nodes (for ND environment)
Sync1 = AdminControl.completeObjectName('type=NodeSync,node=Node01,*')
AdminControl.invoke(Sync1, 'sync')
```

## Application Deployment

### EAR Deployment
```python
# Install application using WSADMIN
AdminApp.install('/path/to/myapp.ear', 
    ['-node', 'Node01',
     '-server', 'server1',
     '-contextroot', '/myapp',
     '-appname', 'MyApplication',
     '-MapModulesToServers', [['MyApp', 'myapp.war', 'WebSphere:cell=Cell01,node=Node01,server=server1']]])

AdminConfig.save()

# Start application
appManager = AdminControl.queryNames('cell=Cell01,node=Node01,type=ApplicationManager,process=server1,*')
AdminControl.invoke(appManager, 'startApplication', 'MyApplication')

# Update application
AdminApp.update('MyApplication', 'app', 
    ['-operation', 'update',
     '-contents', '/path/to/updated_myapp.ear'])

AdminConfig.save()

# Uninstall application
AdminApp.uninstall('MyApplication')
AdminConfig.save()
```

### Enterprise Application Configuration
```xml
<!-- ibm-web-bnd.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<web-bnd xmlns="http://websphere.ibm.com/xml/ns/javaee"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://websphere.ibm.com/xml/ns/javaee 
         http://websphere.ibm.com/xml/ns/javaee/ibm-web-bnd_1_2.xsd"
         version="1.2">
    
    <virtual-host name="default_host"/>
    
    <resource-ref name="jdbc/MyDataSource" binding-name="jdbc/MyDataSource"/>
    
    <resource-env-ref name="jms/MyConnectionFactory" 
                     binding-name="jms/MyConnectionFactory"/>
    
    <message-destination-ref name="jms/MyQueue" 
                           binding-name="jms/MyQueue"/>
</web-bnd>

<!-- ibm-ejb-jar-bnd.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<ejb-jar-bnd xmlns="http://websphere.ibm.com/xml/ns/javaee"
             xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             xsi:schemaLocation="http://websphere.ibm.com/xml/ns/javaee 
             http://websphere.ibm.com/xml/ns/javaee/ibm-ejb-jar-bnd_1_2.xsd"
             version="1.2">
    
    <session name="MySessionBean">
        <interface class="com.company.MySessionBeanRemote" 
                  binding-name="ejb/MySessionBean"/>
    </session>
</ejb-jar-bnd>
```

## Clustering & High Availability

### Cluster Creation
```python
# Create cluster using WSADMIN
cluster1 = AdminConfig.create('ServerCluster', 
    AdminConfig.getid('/Cell:Cell01/'),
    [['name', 'MyCluster']])

# Add first member
member1 = AdminConfig.create('ClusterMember', cluster1,
    [['memberName', 'server1'],
     ['node', 'Node01']])

# Add second member
member2 = AdminConfig.create('ClusterMember', cluster1,
    [['memberName', 'server2'],
     ['node', 'Node02']])

# Configure cluster properties
AdminConfig.modify(cluster1, 
    [['preferLocal', 'true'],
     ['sendEOIs', 'true']])

AdminConfig.save()

# Start cluster
clusterMgr = AdminControl.completeObjectName('cell=Cell01,type=ClusterMgr,*')
AdminControl.invoke(clusterMgr, 'startSingleCluster', 'MyCluster')

# Stop cluster
AdminControl.invoke(clusterMgr, 'stopSingleCluster', 'MyCluster')
```

### Load Balancing Configuration
```python
# Configure HTTP transport for load balancing
transportChain = AdminConfig.getid('/Node:Node01/Server:server1/TransportChannelService:/HTTPTransport:HTTP_1/')
httpChannel = AdminConfig.list('HTTPInboundChannel', transportChain)
AdminConfig.modify(httpChannel, [['port', '9080']])

# Configure session replication
sessionMgmt = AdminConfig.list('SessionManager')
AdminConfig.modify(sessionMgmt, 
    [['sessionDatabasePersistence', [['datasourceJNDIName', 'jdbc/SessionDS'],
                                    ['userId', 'db2user'],
                                    ['password', 'db2pass'],
                                    ['tableName', 'sessions']]]])

# Enable DRS (Data Replication Service)
replicationDomain = AdminConfig.create('ReplicationDomain', 
    AdminConfig.getid('/Cell:Cell01/'),
    [['name', 'DefaultDomain']])

AdminConfig.save()
```

## Security Configuration

### Global Security Setup
```python
# Enable global security
sec = AdminConfig.getid('/Security:/')
AdminConfig.modify(sec, [['enabled', 'true']])

# Configure LDAP user registry
ldapUR = AdminConfig.create('LDAPUserRegistry', sec,
    [['primaryAdminId', 'wasadmin'],
     ['realm', 'ldap.company.com'],
     ['host', 'ldap.company.com'],
     ['port', '389'],
     ['bindDN', 'cn=wasadmin,ou=users,dc=company,dc=com'],
     ['bindPassword', 'SecurePass123'],
     ['baseDN', 'ou=users,dc=company,dc=com'],
     ['searchTimeout', '120']])

# Configure LDAP connection pool
AdminConfig.modify(ldapUR, 
    [['connectionPool', [['enabled', 'true'],
                        ['initPoolSize', '1'],
                        ['maxPoolSize', '10'],
                        ['poolTimeOut', '0']]]])

AdminConfig.save()

# Configure SSL
sslConfig = AdminConfig.create('SSLConfig', 
    AdminConfig.getid('/Cell:Cell01/Security:/'),
    [['alias', 'DefaultSSLSettings'],
     ['keyStoreName', 'NodeDefaultKeyStore'],
     ['trustStoreName', 'NodeDefaultTrustStore'],
     ['clientKeyAlias', 'default'],
     ['serverKeyAlias', 'default']])

AdminConfig.save()
```

### Role-Based Security
```python
# Configure application security roles
app = AdminConfig.getid('/Deployment:MyApplication/')
appSecurity = AdminConfig.list('ApplicationConfig', app)

# Map security roles to users/groups
roleMapping = AdminConfig.create('RoleAssignment', appSecurity,
    [['roleName', 'Administrator'],
     ['everyone', 'false'],
     ['allAuthenticatedUsers', 'false']])

# Add users to role
userMapping = AdminConfig.create('UserMapping', roleMapping,
    [['name', 'wasadmin']])

# Add groups to role
groupMapping = AdminConfig.create('GroupMapping', roleMapping,
    [['name', 'Administrators']])

AdminConfig.save()

# Configure method-level security
ejbModule = AdminConfig.getid('/Deployment:MyApplication/ApplicationDeployment:/Module:MyEJBModule/')
ejbSecurity = AdminConfig.list('EJBModuleConfiguration', ejbModule)

methodPermission = AdminConfig.create('MethodPermission', ejbSecurity,
    [['roles', ['Administrator', 'PowerUser']],
     ['methods', [['ejbName', 'MySessionBean'],
                 ['methodIntf', 'Remote'],
                 ['methodName', 'criticalMethod']]]])

AdminConfig.save()
```

## Performance Tuning

### JVM Tuning
```python
# Configure JVM settings
jvm = AdminConfig.getid('/Node:Node01/Server:server1/JavaProcessDef:/JavaVirtualMachine:/')

# Set heap sizes
AdminConfig.modify(jvm, 
    [['initialHeapSize', 1024],
     ['maximumHeapSize', 4096]])

# Configure garbage collection
AdminConfig.modify(jvm, 
    [['genericJvmArguments', 
      '-Xgcpolicy:gencon -Xmn1024m -Xcompressedrefs -Xshareclasses']])

# Set system properties
systemProperties = AdminConfig.list('Property', jvm)
AdminConfig.create('Property', jvm,
    [['name', 'com.ibm.ws.classloader.strict'],
     ['value', 'true']])

AdminConfig.save()
```

### Connection Pool Tuning
```python
# Configure data source connection pool
dataSource = AdminConfig.getid('/DataSource:MyDataSource/')
connectionPool = AdminConfig.list('ConnectionPool', dataSource)

AdminConfig.modify(connectionPool,
    [['connectionTimeout', '30'],
     ['maxConnections', '100'],
     ['minConnections', '10'],
     ['reapTime', '180'],
     ['unusedTimeout', '1800'],
     ['agedTimeout', '0'],
     ['purgePolicy', 'EntirePool']])

# Configure statement cache
AdminConfig.modify(dataSource,
    [['statementCacheSize', '50']])

AdminConfig.save()

# Configure web container thread pool
webContainer = AdminConfig.getid('/Server:server1/WebContainer:/')
threadPool = AdminConfig.list('ThreadPool', webContainer)

AdminConfig.modify(threadPool,
    [['minimumSize', '10'],
     ['maximumSize', '50'],
     ['keepAliveTime', '5000']])

AdminConfig.save()
```

## Monitoring & Diagnostics

### Performance Monitoring Infrastructure (PMI)
```python
# Enable PMI
pmiService = AdminConfig.getid('/Node:Node01/Server:server1/PMIService:/')
AdminConfig.modify(pmiService, [['enable', 'true']])

# Configure PMI modules
pmiModules = AdminConfig.list('PMIModule', pmiService)
for module in pmiModules.split('\n'):
    if 'servletSessionsModule' in module:
        AdminConfig.modify(module, [['enable', 'true']])
    if 'connectionPoolModule' in module:
        AdminConfig.modify(module, [['enable', 'true']])

AdminConfig.save()

# Query PMI statistics using AdminControl
perfMBean = AdminControl.queryNames('WebSphere:type=Perf,node=Node01,server=server1,*')
stats = AdminControl.invoke(perfMBean, 'getStatsArray', '[recursive true]')
print stats
```

### Request Metrics
```python
# Enable Request Metrics
rmService = AdminConfig.getid('/ApplicationServer:server1/RequestMetrics:/')
AdminConfig.modify(rmService, [['enable', 'true']])

# Configure trace level
AdminConfig.modify(rmService, [['traceLevel', 'HOPS']])

# Add custom filters
filter1 = AdminConfig.create('RMFilter', rmService,
    [['enable', 'true'],
     ['filterName', 'SlowRequests'],
     ['filterType', 'URI'],
     ['filterValue', '/myapp/*']])

AdminConfig.save()

# Query request metrics
rmMBean = AdminControl.queryNames('WebSphere:type=RequestMetrics,node=Node01,server=server1,*')
data = AdminControl.invoke(rmMBean, 'listData')
print data
```

## JVM Management

### Heap Dump Analysis
```bash
# Generate heap dump
kill -3 <websphere_pid>

# Or use wsadmin
wsadmin -lang jython -c "
jvm = AdminControl.queryNames('type=JVM,node=Node01,process=server1,*')
AdminControl.invoke(jvm, 'generateHeapDump')
"

# Configure automatic heap dump
# Add to JVM arguments: -Xdump:heap:events=systhrow,filter=java/lang/OutOfMemoryError
```

### Thread Dump Collection
```python
# Generate thread dump using wsadmin
jvm = AdminControl.queryNames('type=JVM,node=Node01,process=server1,*')
threadDump = AdminControl.invoke(jvm, 'dumpThreads')
print threadDump

# Or using kill signal
# kill -3 <websphere_pid>
```

### Garbage Collection Tuning
```python
# Configure GC policy
jvm = AdminConfig.getid('/Node:Node01/Server:server1/JavaProcessDef:/JavaVirtualMachine:/')
AdminConfig.modify(jvm, 
    [['genericJvmArguments', 
      '-Xgcpolicy:balanced -Xmx4g -Xms2g -Xmn1g -Xcompressedrefs -verbose:gc -Xverbosegclog:gc.log']])

AdminConfig.save()
```

## Database Connectivity

### Data Source Configuration
```python
# Create JDBC provider
jdbcProvider = AdminConfig.create('JDBCProvider', 
    AdminConfig.getid('/Node:Node01/Server:server1/'),
    [['name', 'DB2Provider'],
     ['description', 'DB2 Universal JDBC Driver Provider'],
     ['implementationClassName', 'com.ibm.db2.jcc.DB2ConnectionPoolDataSource'],
     ['classpath', '${DB2_JCC_DRIVER_PATH}/db2jcc4.jar:${DB2_JCC_DRIVER_PATH}/db2jcc_license_cu.jar']])

# Create data source
dataSource = AdminConfig.create('DataSource', jdbcProvider,
    [['name', 'DB2DataSource'],
     ['jndiName', 'jdbc/DB2DataSource'],
     ['description', 'DB2 Production Database'],
     ['authMechanismPreference', 'BASIC_PASSWORD'],
     ['authDataAlias', 'Node01/db2alias']])

# Configure custom properties
resourceProps = AdminConfig.create('J2EEResourcePropertySet', dataSource, [])
AdminConfig.create('J2EEResourceProperty', resourceProps,
    [['name', 'serverName'], ['value', 'db2server.company.com']])
AdminConfig.create('J2EEResourceProperty', resourceProps,
    [['name', 'portNumber'], ['value', '50000']])
AdminConfig.create('J2EEResourceProperty', resourceProps,
    [['name', 'databaseName'], ['value', 'PRODDB']])
AdminConfig.create('J2EEResourceProperty', resourceProps,
    [['name', 'driverType'], ['value', '4']])

AdminConfig.save()

# Test connection
dataSourceMBean = AdminControl.queryNames('type=DataSource,name=DB2DataSource,*')
result = AdminControl.invoke(dataSourceMBean, 'testConnection')
print result
```

### Connection Pool Monitoring
```python
# Monitor connection pool statistics
connectionPoolMBean = AdminControl.queryNames('type=ConnectionPool,name=DB2DataSource,*')
poolStats = AdminControl.invoke(connectionPoolMBean, 'showPoolContents')
print "Pool Statistics:"
print poolStats

# Get detailed pool information
poolSize = AdminControl.getAttribute(connectionPoolMBean, 'PoolSize')
freePoolSize = AdminControl.getAttribute(connectionPoolMBean, 'FreePoolSize')
print "Pool Size: " + poolSize
print "Free Pool Size: " + freePoolSize
```

## Message Queue Integration

### JMS Configuration
```python
# Create SIB (Service Integration Bus)
sibus = AdminConfig.create('SIBus', 
    AdminConfig.getid('/Cell:Cell01/'),
    [['name', 'MyBus'],
     ['description', 'Production message bus']])

# Add bus member
busMember = AdminConfig.create('SIBusMembers', sibus,
    [['node', 'Node01'],
     ['server', 'server1']])

AdminConfig.save()

# Create JMS connection factory
jmsProvider = AdminConfig.getid('/Node:Node01/Server:server1/JMSProvider:Default Messaging Provider/')
qcf = AdminConfig.create('GenericJMSConnectionFactory', jmsProvider,
    [['name', 'MyQueueConnectionFactory'],
     ['jndiName', 'jms/MyQueueConnectionFactory'],
     ['busName', 'MyBus']])

# Create JMS queue
queue = AdminConfig.create('GenericJMSDestination', jmsProvider,
    [['name', 'MyQueue'],
     ['jndiName', 'jms/MyQueue'],
     ['busName', 'MyBus']])

AdminConfig.save()

# Create SIB destination
sibDestination = AdminConfig.create('SIBDestination', sibus,
    [['identifier', 'MyQueue'],
     ['type', 'Queue'],
     ['description', 'Production queue']])

AdminConfig.save()
```

### Message Driven Bean Configuration
```xml
<!-- ejb-jar.xml -->
<enterprise-beans>
    <message-driven>
        <ejb-name>OrderProcessor</ejb-name>
        <ejb-class>com.company.OrderProcessorBean</ejb-class>
        <messaging-type>javax.jms.MessageListener</messaging-type>
        
        <activation-config>
            <activation-config-property>
                <activation-config-property-name>destination</activation-config-property-name>
                <activation-config-property-value>jms/OrderQueue</activation-config-property-value>
            </activation-config-property>
            <activation-config-property>
                <activation-config-property-name>destinationType</activation-config-property-name>
                <activation-config-property-value>javax.jms.Queue</activation-config-property-value>
            </activation-config-property>
        </activation-config>
    </message-driven>
</enterprise-beans>
```

## Troubleshooting

### Common Issues & Solutions
| Issue | Symptoms | Solution |
|-------|----------|----------|
| `OutOfMemoryError` | Application crashes, heap dumps | Increase heap size, analyze heap dumps |
| `ClassNotFoundException` | Application fails to start | Check classpath, shared libraries |
| `Connection timeout` | Database connection errors | Tune connection pool settings |
| `Port conflicts` | Server fails to start | Change port numbers, check netstat |
| `Session replication fails` | User sessions lost | Check DRS, database persistence |

### Log Analysis
```bash
# WebSphere log locations
tail -f /opt/IBM/WebSphere/AppServer/profiles/AppSrv01/logs/server1/SystemOut.log
tail -f /opt/IBM/WebSphere/AppServer/profiles/AppSrv01/logs/server1/SystemErr.log
tail -f /opt/IBM/WebSphere/AppServer/profiles/AppSrv01/logs/server1/ffdc/*

# Enable trace for specific components
wsadmin -lang jython -c "
traceService = AdminControl.queryNames('type=TraceService,node=Node01,process=server1,*')
AdminControl.invoke(traceService, 'setTraceSpecification', 'com.ibm.ws.webcontainer.*=all:com.ibm.ws.ejb.*=debug')
"

# View current trace specification
wsadmin -lang jython -c "
traceService = AdminControl.queryNames('type=TraceService,node=Node01,process=server1,*')
currentTrace = AdminControl.getAttribute(traceService, 'traceSpecification')
print currentTrace
"
```

### Performance Analysis
```python
# Monitor servlet performance
servletStats = AdminControl.queryNames('type=ServletStats,name=MyServlet,*')
responseTime = AdminControl.getAttribute(servletStats, 'ResponseTime')
throughput = AdminControl.getAttribute(servletStats, 'Throughput')
print "Response Time: " + str(responseTime)
print "Throughput: " + str(throughput)

# Monitor EJB performance
ejbStats = AdminControl.queryNames('type=EJBStats,name=MyEJB,*')
methodCalls = AdminControl.getAttribute(ejbStats, 'MethodCallCount')
avgTime = AdminControl.getAttribute(ejbStats, 'AverageMethodTime')
print "Method Calls: " + str(methodCalls)
print "Average Time: " + str(avgTime)

# Thread pool monitoring
threadPoolMBean = AdminControl.queryNames('type=ThreadPool,name=WebContainer,*')
poolSize = AdminControl.getAttribute(threadPoolMBean, 'PoolSize')
activeThreads = AdminControl.getAttribute(threadPoolMBean, 'ActiveCount')
print "Pool Size: " + str(poolSize)
print "Active Threads: " + str(activeThreads)
```

### Diagnostic Tools
```bash
# Collect logs and configuration
/opt/IBM/WebSphere/AppServer/bin/collector.sh /tmp/was_collector.zip

# IBM Support Assistant (ISA)
/opt/IBM/ISA/bin/ISA.sh

# Memory analyzer for heap dump analysis
/opt/IBM/MemoryAnalyzer/MemoryAnalyzer &

# Thread and Monitor Dump Analyzer
/opt/IBM/TMDA/tmda.sh

# Performance analysis with Tivoli Performance Viewer
/opt/IBM/WebSphere/AppServer/bin/perfViewer.sh
```

---

## Resources
- [IBM WebSphere Application Server Documentation](https://www.ibm.com/docs/en/was)
- [WebSphere Application Server Network Deployment](https://www.ibm.com/docs/en/was-nd)
- [WebSphere Performance Tuning Guide](https://www.ibm.com/support/pages/websphere-application-server-performance-tuning-toolkit)
- [IBM Developer WebSphere Resources](https://developer.ibm.com/websphere/)
- [WebSphere Support and Troubleshooting](https://www.ibm.com/support/pages/websphere-application-server)

---
*Enterprise IBM WebSphere cheat sheet compiled for production environments. Contributions welcome!*