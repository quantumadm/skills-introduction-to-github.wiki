
Welcome to the skills-introduction-to-github wiki!
<pre>
wmic process get /format:list
WMIC process where "Name like '%host%'" get /format:list
WMIC process where "Name like '%host%'"

wmic os get Caption,CSDVersion,CSName,Version /format:LIST
wmic cpu get MaxClockSpeed,Name,NumberOfEnabledCore,NumberOfLogicalProcessors /format:LIST
wmic logicaldisk get Caption, FileSystem,FreeSpace,Size /format:TABLE
wmic diskdrive get Caption,MediaType,SIZE /format:TABLE
wmic useraccount get Disabled,Name /format:TABLE
wmic qfe get /format:TABLE
wmic path softwarelicensingservice get OA3xOriginalProductKey /format:VALUE
wmic useraccount get Disabled,Name /format:CSV > a.csv
wmic useraccount get Disabled,Name /format:HFORM > b.html

wmic Process get * /format:list
wmic process get /?

wmic process get name,creationdate
wmic process where 'name = "winlogon.exe"' get creationdate

</pre>