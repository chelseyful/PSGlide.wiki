# GlideFactory class
## Overview
An interface to a table and its records. Designed to work similarly to the official [GlideRecord server-side API](https://developer.servicenow.com/app.do#!/api_doc?v=newyork&id=c_GlideRecordScopedAPI) developers are already familiar with.

## Constructors
### GlideFactory(instanceName, credentials)
1. **instanceName** : [string](https://docs.microsoft.com/en-us/dotnet/api/system.string?view=netframework-4.8)  
   The name portion of a Service-Now instance URL.  
   Example; https://contoso.service-no
2. credentials : [System.Management.Automation.PSCredential](https://docs.microsoft.com/en-us/dotnet/api/system.management.automation.pscredential?view=pscore-6.2.0)  
  A native PowerShell object that contains a user name and encrypted password. The authentication token for API calls to this instance will be derived from this provided object

Generates the scaffolding required to create objects bound to the provided ServiceNow instance; such as GlideRecord objects.

Non-interactive example
```
$user = 'FakeUser'
$secret = ConvertTo-SecureString 'F@kePassw0rd' -AsPlainText -Force
$creds = [PSCredential]::new($user, $secret)
$server = [GlideFactory]::new('contoso', $creds)
```

Interactive example
```
$creds = Get-Credential
$server = [GlideFactory]::new('contoso', $creds)
```
## Methods
### getURL() : [string](https://docs.microsoft.com/en-us/dotnet/api/system.string?view=netframework-4.8)
Returns the calculated API endpoint URL for the ServiceNow instance the GlideFactory is bound to
### getParams() : [hashTable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.hashtable?view=netframework-4.8)
Returns the request headers used by this GlideFactory when fulfilling API calls
### getAuthString() : [string](https://docs.microsoft.com/en-us/dotnet/api/system.string?view=netframework-4.8)
Returns the encoded authentication string used for API calls against this GlideFactory instance
### newGlideRecord(tableName) : GlideRecord
1. **tableName** : [string](https://docs.microsoft.com/en-us/dotnet/api/system.string?view=netframework-4.8)  
   The name of the table to bind this GlideRecord to
```
$creds = Get-Credential
$server = [GlideFactory]::new('contoso', $creds)
$grIncident = $server.newGlideRecord('incident')
```
## Notes