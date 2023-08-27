

<pre>
- OS and VM
unix:linux(RHEL,suse,gnu),AIX,HP-UX,Solaris
vm:VMware, PowerVM, HyperV, OracleVM
cloud:IBM cloud, AWS, Azure
windows server, windows
- DB
Oracle,DB2,Postgres,MSSQL,SQLite,MySQL,AWS RDS, AWS DB services
- APP Server
WebSphere,WebLogic,tuxedo,Tomcat
- dev
js,java,C,python,perl,php......
- Documentation with MSoffice and html
- Software for many vendors

example
Windows information tip 
with /format:LIST or /format:TABLE or /format:CSV or /format:HFORM

- OS
wmic os get /?
wmic os get /format:LIST
wmic os get /format:TABLE
wmic os get /format:CSV
wmic os get /format:HFORM
wmic os get Caption,CSDVersion,CSName,Version,Manufacturer /format:LIST 

- CPU
wmic cpu /?
wmic cpu get /format:LIST
wmic cpu get /format:TABLE
wmic cpu get /format:CSV
wmic cpu get /format:HFORM
wmic cpu get MaxClockSpeed,Name,NumberOfEnabledCore,NumberOfLogicalProcessors /format:LIST

- MEMORY
WMIC PATH Win32_PerfFormattedData_PerfOS_Memory GET /?
WMIC PATH Win32_PerfFormattedData_PerfOS_Memory GET /FORMAT:LIST
WMIC PATH Win32_PerfFormattedData_PerfOS_Memory GET /FORMAT:TABLE
WMIC PATH Win32_PerfFormattedData_PerfOS_Memory GET /FORMAT:CSV
WMIC PATH Win32_PerfFormattedData_PerfOS_Memory GET /FORMAT:HFORM

- DISK
-- virtual disk
wmic logicaldisk /?
wmic logicaldisk get /format:LIST
wmic logicaldisk get /format:TABLE
wmic logicaldisk get /format:CSV
wmic logicaldisk get /format:HFORM
wmic logicaldisk get Caption, FileSystem,FreeSpace,Size /format:TABLE
-- physical disk
wmic logicaldisk /?
wmic diskdrive get /format:LIST
wmic diskdrive get /format:TABLE
wmic diskdrive get /format:CSV
wmic diskdrive get /format:HFORM
wmic diskdrive get Caption,MediaType,SIZE /format:TABLE

- USERS
wmic useraccount /?
wmic useraccount get Disabled,Name /format:TABLE
wmic useraccount get Disabled,Name /format:CSV > a.csv
wmic useraccount get Disabled,Name /format:HFORM > b.html

- verify processes
wmic process get /?
wmic process get /format:list
wmic process get name,CreationDate
WMIC process where "Name like '%host%'" get /format:list
WMIC process where "Name like '%host%'"
wmic Process get * /format:list
wmic process get name,creationdate
wmic process where 'name = "winlogon.exe"' get creationdate
powershell "Get-Process"
powershell "Get-Process| Format-List -Property ProcessName,StartTime,id"
powershell "Get-Process -id プロセスID| Format-List -Property ProcessName,StartTime,id"
powershell gwmi Win32_PerfFormattedData_PerfProc_Process
sample)powershell "gwmi Win32_PerfFormattedData_PerfProc_Process | ? Name -LIKE \"winlogon\" "
sample)powershell "gwmi Win32_PerfFormattedData_PerfProc_Process | ? Name -LIKE \"winlogon\" | ft Name,IDProcess,PercentProcessorTime,WorkingSet,VirtualBytes"
powershell -c ps
powershell -c "ps | ft ProcessName,Id"
powershell -c "ps | ft ProcessName,Id,Handles"

- fix history
wmic qfe get /format:TABLE

- product key
wmic path softwarelicensingservice get OA3xOriginalProductKey /format:VALUE

- remote
winrm quickconfig
wmic /node:<PC_name or IP_Address> /user:<Administrator USER> /password:<passord> os get Caption,CSDVersion,CSName,Version
wmic /node:<PC_name or IP_Address> /user:<USERNAME> /password:<PASSWORD> process call create <RUN_PROCESS_NAME>
Sample> wmic /node:"192.168.1.10" /user:"admin" /password:"passwordkey" process call create "cmd.exe /C c:\tmp\sample.bat"

- wmic with where 
WMIC process WHERE "Name LIKE '%win%'" GET Name,ProcessId,CommandLine /FORMAT:CSV
WMIC process WHERE "Name LIKE '%win%'" GET Name,creationdate,ProcessId,CommandLine /FORMAT:CSV 
WMIC process WHERE "Name LIKE '%host%'" GET Name,ProcessId,CommandLine /FORMAT:CSV | more > %TEMP%\wmic.out
type %TEMP%\wmic.out
FOR /F "delims=, tokens=2,3,4" %i IN (%TEMP%\wmic.out) DO ECHO %k %i
del %TEMP%\wmic.out

- wmic with for


</pre>