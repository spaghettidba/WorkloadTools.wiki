# SqlWorkload

SqlWorkload is a command line tool to start workload collection, analyze the collected data and replay the workload to a target machine.

The main concepts in SqlWorkload are two: **Listeners** and **Consumers**.

Listeners allow SqlWorkload to capture workload events from a source and publish them to a list of consumers. An instance of SqlWorkload can make use of a single listener, but it can publish the events to multiple consumers at the same time.

![SqlWorkload Architecture](./Images/SqlWorkload-Architecture.png)

## Command line switches

SqlWorkload accepts two command line switches:

`--Log` Path to the log file

`--File` Path to the `.JSON` configuration file

In fact, SqlWorkload supports a multitude of parameters and specifying them all in the command line can become really tedious. For this reason, SqlWorkload supports `.JSON` configuration files.

A typical `.JSON` file looks like this:

```TEXT
{
    // This section is fixed
    "Controller": {

        // The Listener section describes how to capture the events.
        // There is always one listener and zero or more consumers
        "Listener":
        {
            // The main parameter here is the class type of the Listener
            // At the moment, four Listener types are supported
            // - ExtendedEventsWorkloadListener
            // - SqlTraceWorkloadListener
            // - ProfilerWorkloadListener
            // - FileWorkloadListener
            "__type": "ExtendedEventsWorkloadListener",

            // Each Listener type has its own set of Properties
            // that you can set on the .JSON file
            // See the documentation of each listener type
            // for the list and description of the supported Properties.

            // The ConnectionInfo describes how to connect the Listener
            // Many (but not all) listener types support this property
            "ConnectionInfo":
            {
                "ServerName": "SQLDEMO\\SQL2014",
                // If you omit the UserName/Password, Windows authentication
                // will be used
                "UserName": "sa",
                "Password": "P4$$w0rd!"
            },

            // Filters for the workload
            // These are not mandatory, you can omit them
            // if you don't need to filter.
            // Prepend the '^' character to exclude the value
            "DatabaseFilter": "DS3",
            "ApplicationFilter" : "SomeAppName",
            "HostFilter" : "MyComputer",
            "LoginFilter": "sa"
        },

        // This section contains the list of the consumers
        // The list can contain 0 to N consumers of different types
        "Consumers":
        [
            {
                // This is the type of the consumer
                // Four types are available at the moment:
                // - ReplayConsumer
                // - AnalysisConsumer
                // - WorkloadFileWriterConsumer
                "__type": "ReplayConsumer",

                // The same considerations for ConnectionInfo
                // valid for the Listener apply here as well
                // See the documentation of the individual
                // Consumer type for the list of the supported properties
                "ConnectionInfo":
                {
                    "ServerName": "SQLDEMO\\SQL2016",
                    "DatabaseName": "DS3",
                    "UserName": "sa",
                    "Password": "P4$$w0rd!"
                }
            },
            {
                // Here is another example with the AnalysisConsumer
                "__type": "AnalysisConsumer",

                // ConnectionInfo
                "ConnectionInfo": 
                {
                    "ServerName": "SQLDEMO\\SQL2016",
                    "DatabaseName": "DS3",
                    // This "SchemaName" parameter is important, because it 
                    // decides where the analysis data is written to
                    "SchemaName": "baseline",
                    "UserName": "sa",
                    "Password": "P4$$w0rd!"
                },

                // This decides how often the metrics are aggregated and 
                // written to the target database
                "UploadIntervalSeconds": 60
            }
            // I could add more consumer definitions here...
        ]
    }
}
```
More examples can be found throughout the documentation and in the `/WorkloadTools/Config` folder in the sources.


## Listener types

WorkloadTools includes listeners to collect workload events from a number of sources, depending on your needs. You have listeners to collect events from SqlTrace, Extended Events or from a saved workload file.

Here is the complete list:

- **ExtendedEventsWorkloadListener**: can capture events from an extended events session, using the streaming API or reading the .XEL files in the output folder in an incremental fashion. This is the recommended listener for capturing workloads from a live SQL Server instance.

- **FileWorkloadListener**: reads workload events from a saved workload file

- **ProfilerWorkloadListener**: can capture events from a SQL Server instance by leveraging the profiler API from Microsoft. This listener only works in the 32 bit implementation (the API is only available through a 32 bit DLL) and can have a severe performance impact on the server.

- **SqlTraceWorkloadListener**: captures the workload events by reading the rollover files of a server-side SqlTrace in an incremental fashion. This is the safer and more performant way to work with SqlTrace in older versions of SqlServer

All workload listeners also capture additional metrics about the source system (live SQL Server instance or workload file) and inject these metrics in the workload, in order to better describe the state of the system being observed. These are the metrics collected:

- cpu usage
- wait statistics


## Listener types details

In the following section, you will find the detailed description of each listener type, with all the available properties. Each of these properties can be set from the .json configuration file, depending on the listener type that you are using.

For each property, you will find the property type and the property name (e.g. `string ServerName`).

Optional properties are enclosed in square brackets [] (e.g. `[string Source]`)

Defaults are appended to optional properties (e.g. `[int TraceRolloverCount = 30]`)

### **WorkloadListener**

All listener types inherit from this abstract class. It contains the definition of all the Properties common to every listener type.

**Available properties:**

- `SqlConnectionInfo ConnectionInfo`  
    Describes how to connect to the SQL Server instance that you want to observe.  
    Collectively, the `ConnectionInfo` property can be set by nesting it inside the .JSON configuration file as shown in the example above.
    The `SqlConnectionInfo` object is comprised of many attributes:  
    - `string ServerName`  
        Name of the server to connect to
    - `[string DatabaseName]`  
        Name of the database to open
    - `[string SchemaName]`  
        Name of the schema to which database objects (tables) are written. Applies to `AnalysisConsumer`.
    - `[string UserName]`  
        User Name to connect to the database using SQL Server authentication. When omimtted or when `UseIntegratedSecurity` is set to `True`, Windows authentication is used instead.
    - `[string Password]`  
        Password to authenticate to the SQL Server instance. Ignored when using Windows authentication
    - `[bool UseWindowsAuthentication]`  
        Instructs SqlWorkload to use Windows authentication when connecting to the database server. Is implicitly set to `True` when `UserName` is not set.
    - `[string ApplicationName]`  
        Application Name to use when connecting to the database server.  
- `[string Source]`  
    Depending on the listener type, it can have different meanings. It could be the path to the .sql script that defines how to create the XE session or the SqlTrace or it could be the path to the .sqlite database that contains the events to read. Please refere to the documentation of the individual listener type for more information.
- `[string ApplicationFilter]`  
    Specifies an application filter for the events captured by the listener. Specify here a value to include when matched exactly (e.g. `MyApplication`) or prepend the `^` sign to specify a value to exclude when matched exactly (e.g. `^MyApplication`)
- `[string DatabaseFilter]`  
    Fiter to appy to the Database Name field. 
- `[string HostFilter]`  
    Fiter to appy to the Host Name field. 
- `[string LoginFilter]`  
    Fiter to appy to the Login Name field.
- `[int StatsCollectionIntervalSeconds  = 60]`  
    Listeners can collect performance metrics (performance counters and wait statistics) while collecting execution events. This property controls how often those metrics are collected. The default is 60 seconds.

### **ExtendedEventsWorkloadListener**

The `ExtendedEventsWorkloadListener` reads the events from an Extended Events session. There are two flavours of this listener, that behave in two different ways.

The first type reads the events directly from the stream of the XE session, using the streaming API. This type is the default when working with on-premises instances of SQL Server and whenever the property `FileTargetPath` is not set. 

The second type reads the events from a file target in an incremental manner, keeping track of the last rollover file visited and the offset inside the file. The events are read using the function `sys.fn_xe_file_target_read_file`, which is notoriously CPU intensive, even if specifying which file to read from and the offset inside the file can contribute taming the hunger for CPU cycles of this function. 
This type of ExtendedEventsWorkloadListener is the default for Azure SqlDatabase and whenever the porperty `FileTargetPath` is set.

**Available properties:**

- `[string Source]`  
    Path to the .sql script that defines how to create the XE session. You can refer to the file `/Listener/ExtendedEvents/sqlworkload.sql` under the installation folder to see what a typical script looks like. The numeric placeholders {0},{1},{2} are replaced with the following values:
    - {0} : filters
    - {1} : session type (`DATABASE` | `SERVER`)
    - {2} : principal type (`username` | `server_principal_name`)
- `[string FileTargetPath]`  
    When specified, instructs the listener to read events from the XE file target associated with the session. This is mandatory for Azure SqlDatabase and must be set to the http URL of the blob storage container where the XE data is written to. This information can be configured in the Azure portal, as described in this article https://blogs.msdn.microsoft.com/azuresqldbsupport/2018/03/13/extended-events-capture-step-by-step-walkthgrough/ .  
    When working with a full instance of SQL Server (on-premises instance or Azure VM), this Property can be set to the path of a filesystem folder where the XE file target files are placed.  
    When omitted and not working with Azure SqlDatabase, the streaming API is used to pull the events from the session. 
 - `[string SessionName = sqlworkload]`  
    Name of the XE session. When specifying a custom script to create your own session, this name and the name in the script must match. 

### **FileWorkloadListener**

A `FileWorkloadListener` reads the events from a saved workload file. This is particularly useful when the goal is to replay the same exact workload against a target environment under different conditions, in order to compare the benchmarks.

**Available properties:**

- `[string Source]`  
    Path to the .sqlite database that contains the events to read.
- `[bool SynchronizationMode = true]`  
    When set to `true`, it instructs the listener to raise the events using the same wait times found in your workload. When set to `false`, it does not interpone any wait time between the queries, running them as fast as possible.

### **ProfilerWorkloadListener**

This listener type uses the Profiler API to create a trace and attach to it to read the events. As pointed out multiple times, the Profiler API is 32 bit only, so it won't work on x64 versions of SqlWorkload. **It is not recommended to use this listener type**, because the Profiler API can put a non-negligible load on the server.

**Available properties:**

- `[string Source]`  
    Path to the .tdf trace template to create the trace.

### **SqlTraceWorkloadListener**

This listener type uses a server-side trace to capture the events. Instead of reading the events directly from the file using the API (again, 32 bit only), it uses the T-SQL function [fn_trace_gettable](https://docs.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-trace-gettable-transact-sql?view=sql-server-2017) to read the contents of the trace files directly from the server, without accessing its filesystem. The trace is configured to use rollover files of the size specified in the property `TraceSizeMB`, up to a maximum of rollover files specified by the property `TraceRolloverCount`. The goal is to keep the rollover files as small as possible, so that the listener can query the files without having to scan huge amounts of trace events.

**Available properties:**

- `[string Source]`  
    Path to the .sql script to create the trace. You can refer to the file `/Listener/Trace/sqlworkload.sql` under the installation folder to see what a typical script looks like. The numeric placeholders {0},{1},{2},{3} are replaced with the following values:
    - {0} : trace file size in MB
    - {1} : trace rollover file count
    - {2} : path to the trace file
    - {3} : filters
    For the sake of your own sanity, while you *can* include these placeholders in a custom trace creation script, it is advised to either use the default script (by omitting the property altogether) or use a custom script that already contains all the values explicitly.
- `[int TraceSizeMB = 10]`
    Size in MB of the trace rollover files
- `[int TraceRolloverCount = 30]`
    Maximum number of trace rollover files
- `[int TraceIntervalSeconds = 10]`
    Number of seconds to wait before querying the trace again when `fn_trace_gettable` returns a number of new results < `TraceRowsSleepThreshold`.
- `[int TraceRowsSleepThreshold = 5000]`
    Number of new rows read from the trace files which controls whether the listener will have to wait `TraceIntervalSeconds` before querying again.

## Consumer Types

The workload events captured by the listener are then passed to all the consumers registered to it. The consumers are designed to implement the typical activities that take place during a benchmarking session: saving the workload to a file for later replay, analyzing the workload, replaying the events to a target SQL Server instance (on-premises or in the cloud).

These are the available consumer types:

- **AnalysisConsumer**: processes the events to extract information about the workload. Can “normalize” the batches (strips away parameters and constants) and calculates execution metrics like cpu time, duration, reads and writes. The data is then available for display or for comparison with another analyzed workload.

- **ReplayConsumer**: executes all the batches from the captured workload to a target machine

- **WorkloadFileWriterConsumer**: writes all the events to a target file, so that it can be later used as a source for a replay or for workload analysis.

## Consumer types details
