## Goal
This document aims to create a uniform style for Microsoft Sentinel content provided to and by Microsoft.  We encourage external contributors to follow this same guidance, but this is not enforced.  Microsoft will review and update any query that is pulled into the Microsoft Sentinel UX with the requirements below as needed.

# Detections and Hunting Queries
## Format
File format is [YAML](https://yaml.org/start.html) and should be validated with any YAML syntax validator, there are many online.

## id
<table>
    </thead>
    <tbody>
        <tr>
            <td>Required for Detections and Hunting Queries</td>
        </tr>
    </tbody>
</table>

This is a standard GUID. You can generate from just about any development tool, online GUID generator, or from PowerShell via the [New-GUID cmdlet](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/new-guid?view=powershell-6).
* Must NOT collide with other GUIDs.
* Be cautious when reusing files. 

## kind
<table>
    </thead>
    <tbody>
        <tr>
            <td>Required for Detections Queries only</td>
        </tr>
    </tbody>
</table>

This specifies the kind of detection. Accepted values are:
* "scheduled" - requires defining additional properties listed below (queryFrequency, querPeriod, triggerThreshold, triggerOperator)
* "NRT" - Near Real Time
  
## name
<table>
    </thead>
    <tbody>
        <tr>
            <td>Required for Detections and Hunting Queries</td>
        </tr>
    </tbody>
</table>

A short name of the detection in the form of a label.  This should include what the detection is about without reading the full description. Note that you can use alertDetailsOverride to provide a dynamic name that will make it easier for analysts to understand the alert.
* It should be clear which entities are performing the suspicious activities on which datatype.
* Use **Sentence** case capitalization
* Do **NOT** end with a period
* Length **SHOULD NOT** exceed 50 chars **when possible**
* Terms to avoid (applies also to Description):
<table>
    <thead>
        <tr>
            <th colspan="2">Examples</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Avoid</td>
            <td>Use</td>
        </tr>
        <tr>
            <td>IP</td>
            <td>IPAddress</td>
        </tr>
        <tr>
            <td>Execute</td>
            <td>Run</td>
        </tr>
        <tr>
            <td>Suspicious,Suspect</td>
            <td>Unexpected, Anomalous, Rare</td>
        </tr>
    </tbody>
</table>

## description
<table>
    </thead>
    <tbody>
        <tr>
            <td>Required for Detections and Hunting Queries</td>
        </tr>
    </tbody>
</table>

Details the purpose of the query and any references such as EventID explanations or URL references. Note that you can use alertDetailsOverride to provide a dynamic description that will make it easier for analysts to understand the alert.
* Starts with - "This query searches for" or "Identifies"
* Is not a copy of the name field, it needs to be more descriptive.
* Should attempt to be a max of 5 sentences.
* Do **NOT** Describe the Data source (connector or datatype). 
* Do **NOT** provide a Technical explanation for the query language used. 
* Standard English capitalization for description section.
<table>
    </thead>
    <tbody>
        <tr>
            <td>What NOT to do</td>
            <td>Instead, do this</td>
        </tr>
        <tr>
            <td>clients with a high reverse DNS count could be carrying out scanning activity.  Alert is generated if the IP performing such reverse DNS lookups was not seen doing so in the preceding 7-day period.</td>
            <td>This query identifies IP addresses performing a high rate of reverse DNS lookups and has not been seen doing this lookup in the previous 7 days.</td>
        </tr>
    </tbody>
</table>

## severity
<table>
    </thead>
    <tbody>
        <tr>
            <td>Required for Detections only</td>
        </tr>
    </tbody>
</table>

The level of impact on a target environment caused by the activity the analytic is triggered on should it be a true positive.
* **Low:** Immediate impact is minimal and a threat actor would likely need to conduct multiple steps before achieving impact on an environment.
* **Medium:** The threat actor could perform some impact on the environment with this activity but it would be limited in scope or require additional activity.
* **High:** The activity identified provides the threat actor with wide ranging access to conduct actions on the environment, or is triggered by impact on the environment.

Additional Notes:
* Severity level defaults are not a guarantee of current or environment impact level.
* This applies only to Azure Sentinel analytic templates.  Severity in the Alerts table is otherwise controlled by the security service for which the alert came from.
* You can use alertDetailsOverride to provide a dynamic severity that will depend on the actual outcome of the query.

## requiredDataConnectors
<table>
    </thead>
    <tbody>
        <tr>
            <td>If there is no current data connector mapping, then an open brace must be used - requiredDataConnectors: []</td>
        </tr>
        <tr>
            <td>GitHub contains a general list based on the folder structure - https://github.com/Azure/Azure-Sentinel/tree/master/Detections.</td>
        </tr>
    </tbody>
</table>

## connectorId
<table>
    </thead>
    <tbody>
        <tr>
            <td>Required for Detections and Hunting Queries</td>
        </tr>
    </tbody>
</table>

One or more from the list of [Data Connectors](https://docs.microsoft.com/en-us/azure/sentinel/connect-data-sources).
connectorId: values are not exact matches to the list in the URL above. See reference below dataTypes section for connectorId and dataTypes mapping.	This needs to be the same as the [id value of data connectors](https://github.com/Azure/Azure-Sentinel/blob/master/DataConnectors/Templates/Data%20Connectors%20Template%20Guidance.md#how-to-fill-the-json-template) which is a text field. If the analytic rule or hunting query does not have a data connector dependency this can be blank.

## dataTypes
<table>
    </thead>
    <tbody>
        <tr>
            <td>Required for Detections and Hunting Queries</td>
        </tr>
    </tbody>
</table>

One or more from the list of Data Types in your workspace.  GitHub contains a general list based on [folder structure](https://github.com/Azure/Azure-Sentinel/tree/master/Detections).

**Note:** For partners that create Data Connectors, the connectorId maps to the id value in your JSON.  From the [template](https://github.com/Azure/Azure-Sentinel/blob/master/DataConnectors/Templates/Connector_CEF_template.json) -

**connectorId is based on the "id" in the JSON**

<table>
    </thead>
    <tbody>
        <tr>
            <td>"id": "ProviderNameApplianceName"</td>
        </tr>
    </tbody>
</table>

**dataTypes value is based on "name" in the dataTypes section of the JSON** 

**If the detection or hunting query operates on a Kusto Function/ Parser instead of the table (like Syslog, CommonEventFormat, *_CL), dataTypes should be the Kusto Function name / Parser name and not the table name.**

<table>
    </thead>
    <tbody>
        <tr>
            <td>    "dataTypes": [
        {
            "name": "CommonSecurityLog (DATATYPE_NAME)",
            "lastDataReceivedQuery": "\nCommonSecurityLog\n| where DeviceVendor == \"PROVIDER NAME\"\n
}</td>
        </tr>
    </tbody>
</table>

Table below has the built in connectorId and dataTypes mappings for the UX:

<table class="tg">
<thead>
  <tr>
    <th class="tg-0pky">connectorId</th>
    <th class="tg-0pky">dataType</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-0pky">AWS</td>
    <td class="tg-0pky">AWSCloudTrail</td>
  </tr>
  <tr>
    <td class="tg-0pky">AzureActiveDirectory</td>
    <td class="tg-0pky">SigninLogs | AuditLogs</td>
  </tr>
  <tr>
    <td class="tg-0pky">AzureActiveDirectoryIdentityProtection</td>
    <td class="tg-0pky">SecurityAlert (IPC)</td>
  </tr>
  <tr>
    <td class="tg-0pky">AzureActivity</td>
    <td class="tg-0pky">AzureActivity</td>
  </tr>
  <tr>
    <td class="tg-0pky">AzureAdvancedThreatProtection</td>
    <td class="tg-0pky">SecurityAlert (AATP)</td>
  </tr>
  <tr>
    <td class="tg-0pky">AzureInformationProtection</td>
    <td class="tg-0pky">InformationProtectionLogs_CL | SecurityAlert (AIP)</td>
  </tr>
  <tr>
    <td class="tg-0pky">AzureMonitor(IIS)</td>
    <td class="tg-0pky">W3CIISLog</td>
  </tr>
  <tr>
    <td class="tg-0pky">AzureMonitor(VMInsights)</td>
    <td class="tg-0pky">VMConnection</td>
  </tr>
  <tr>
    <td class="tg-0pky">AzureMonitor(WireData)</td>
    <td class="tg-0pky">WireData</td>
  </tr>
  <tr>
    <td class="tg-0pky">AzureSecurityCenter</td>
    <td class="tg-0pky">SecurityAlert (ASC)</td>
  </tr>
  <tr>
    <td class="tg-0pky">IoT</td>
    <td class="tg-0pky">SecurityAlert (ASC for IoT)</td>
  </tr>
  <tr>
    <td class="tg-0pky">BarracudaCloudFirewall</td>
    <td class="tg-0pky">Syslog(Barracuda)</td>
  </tr>
  <tr>
    <td class="tg-0pky">Barracuda</td>
    <td class="tg-0pky">CommonSecurityLog (Barracuda) | Barracuda_CL</td>
  </tr>
  <tr>
    <td class="tg-0pky">CheckPoint</td>
    <td class="tg-0pky">CommonSecurityLog (CheckPoint)</td>
  </tr>
  <tr>
    <td class="tg-0pky">CiscoASA</td>
    <td class="tg-0pky">CommonSecurityLog (Cisco)</td>
  </tr>
  <tr>
    <td class="tg-0pky">Citrix</td>
    <td class="tg-0pky">CitrixAnalytics_SAlerts_CL</td>
  </tr>
  <tr>
    <td class="tg-0pky">CEF</td>
    <td class="tg-0pky">CommonSecurityLog</td>
  </tr>
  <tr>
    <td class="tg-0pky">CyberArk</td>
    <td class="tg-0pky">CyberArk</td>
  </tr>
  <tr>
    <td class="tg-0pky">DNS</td>
    <td class="tg-0pky">DnsEvents | DnsInventory</td>
  </tr>
  <tr>
    <td class="tg-0pky">ExtraHopNetworks</td>
    <td class="tg-0pky">CommonSecurityLog (‘ExtraHop’)</td>
  </tr>
  <tr>
    <td class="tg-0pky">F5BigIp</td>
    <td class="tg-0pky">F5Telemetry_LTM_CL | F5Telemetry_system_CL | F5Telemetry_ASM_CL</td>
  </tr>
  <tr>
    <td class="tg-0pky">F5</td>
    <td class="tg-0pky">CommonSecurityLog (F5)</td>
  </tr>
  <tr>
    <td class="tg-0pky">Fortinet</td>
    <td class="tg-0pky">CommonSecurityLog (Fortinet)</td>
  </tr>
  <tr>
    <td class="tg-0pky">MicrosoftCloudAppSecurity</td>
    <td class="tg-0pky">SecurityAlert (MCAS) | McasShadowItReporting</td>
  </tr>
  <tr>
    <td class="tg-0pky">MicrosoftDefenderAdvancedThreatProtection</td>
    <td class="tg-0pky">SecurityAlert (MDATP)</td>
  </tr>
  <tr>
    <td class="tg-0pky">MicrosoftThreatProtection</td>
    <td class="tg-0pky">DeviceEvents | DeviceFileEvents | DeviceImageLoadEvents | DeviceInfo | DeviceLogonEvents | DeviceNetworkEvents | DeviceProcessEvents | DeviceRegistryEvents</td>
  </tr>    
  <tr>
    <td class="tg-0pky">WAF</td>
    <td class="tg-0pky">AzureDiagnostics (Application Gateways)</td>
  </tr>
  <tr>
    <td class="tg-0pky">Office365</td>
    <td class="tg-0pky">OfficeActivity (SharePoint) | OfficeActivity (Exchange) | OfficeActivity (Teams)</td>
  </tr>
  <tr>
    <td class="tg-0pky">OfficeATP</td>
    <td class="tg-0pky">SecurityAlert (Office 365 Security &amp; Compliance)</td>
  </tr>
  <tr>
    <td class="tg-0pky">OneIdentity</td>
    <td class="tg-0pky">CommonSecurityLog (OneIdentity)</td>
  </tr>
  <tr>
    <td class="tg-0pky">PaloAltoNetworks</td>
    <td class="tg-0pky">CommonSecurityLog (PaloAlto)</td>
  </tr>
  <tr>
    <td class="tg-0pky">SecurityEvents</td>
    <td class="tg-0pky">SecurityEvents</td>
  </tr>
  <tr>
    <td class="tg-0pky">Symantec</td>
    <td class="tg-0pky">SymantecICDx_CL</td>
  </tr>
  <tr>
    <td class="tg-0pky">Syslog</td>
    <td class="tg-0pky">Syslog</td>
  </tr>
  <tr>
    <td class="tg-0pky">ThreatIntelligenceTaxii</td>
    <td class="tg-0pky">ThreatIntelligenceIndicator</td>
  </tr>
  <tr>
    <td class="tg-0pky">ThreatIntelligence</td>
    <td class="tg-0pky">ThreatIntelligenceIndicator</td>
  </tr>
  <tr>
    <td class="tg-0pky">TrendMicro</td>
    <td class="tg-0pky">CommonSecurityLog (TrendMicroDeepSecurity)</td>
  </tr>
  <tr>
    <td class="tg-0pky">WindowsEventForwarding</td>
    <td class="tg-0pky">WindowsEvent</td>
  </tr>
  <tr>
    <td class="tg-0pky">WindowsFireWall</td>
    <td class="tg-0pky">WindowsFirewall</td>
  </tr>
  <tr>
    <td class="tg-0pky">Zscaler</td>
    <td class="tg-0pky">CommonSecurityLog (Zscaler)</td>
  </tr>
</tbody>
</table>

## queryPeriod
<table>
    </thead>
    <tbody>
        <tr>
            <td>Required for Scheduled Detections only</td>
        </tr>
    </tbody>
</table>

The time frame that the query will run across, such as the last 3 days.
* Expressed in Kusto Query Language (KQL) TimeSpan Format (for example - 3 days is 3d, 2 hours is 2h).
* Any learning or reference period **MUST** be included within this time. 
* Maximal Value Supported (technical limitation): **14d**

## queryFrequency
<table>
    </thead>
    <tbody>
        <tr>
            <td>Required for Scheduled Detections only</td>
        </tr>
    </tbody>
</table>

How often the query runs against the data. Queries can run as frequent as every 5 minutes or as infrequent as every 2 weeks.
* Expressed in [Kusto Query Language](https://docs.microsoft.com/en-us/azure/kusto/query/index) (KQL) [TimeSpan](https://docs.microsoft.com/en-us/azure/kusto/query/scalar-data-types/timespan) Format
* QueryFrequency must be less than, or equal to, the QueryPeriod.
* If the QueryPeriod is greater than or equal to 2 days (2d), the QueryFrequency value **MUST NOT** be less than 1 hour (1h) and is usually only used for High severity detections
* Customer can adjust lower if they see fit, but we don't want to impact perf in customers environments by default.

## triggerOperator
<table>
    </thead>
    <tbody>
        <tr>
            <td>Required for Scheduled Detections only</td>
        </tr>
    </tbody>
</table>

Indicates the mechanism that triggers the alert, such as **greater than** a count of 6 (in this case, an alert will be triggered if the number of results returned from the query is higher than 6).

Supported values:
* gt – Greater Than
* lt – Less Than
* eq – Equal To

## triggerThreshold
<table>
    </thead>
    <tbody>
        <tr>
            <td>Required for Scheduled Detections only</td>
        </tr>
    </tbody>
</table>

Indicates the threshold count related to the mechanism that triggers the alert, such as equal to **1**.

Supported Values:
* Int – Any integer between 0 and 10000.

If the AlertTriggerOperator is set to Greater Than and the AlertTriggerThreshold is set to 1, then the alert will trigger if the number of results from the query is higher than 1.

## tactics
<table>
    </thead>
    <tbody>
        <tr>
            <td>Required for Detections and Hunting Queries</td>
        </tr>
    </tbody>
</table>

Relevant [MITRE Tactics](https://attack.mitre.org/tactics/enterprise/). Note that you can use alertDetailsOverride to provide a dynamic tactic that will depend on the actual outcome of the query.
* The name MUST NOT have any spaces
* Example – InitialAccess or LateralMovement

## relevantTechniques
<table>
    </thead>
    <tbody>
        <tr>
            <td>Required for Detections and Hunting Queries</td>
        </tr>
    </tbody>
</table>

Relevant [MITRE Techniques](https://attack.mitre.org/matrices/enterprise/) ID 
* **MUST** match MITRE Tactics
* Example: T1100 or T1120

## query
<table>
    </thead>
    <tbody>
        <tr>
            <td>Required for Detections and Hunting Queries</td>
        </tr>
    </tbody>
</table>

This is the query that will run every "QueryFrequency" time, and trigger an alert if the number of results from the query meets the condition defined in "triggerThreshold" and "triggerOperator". <br>
[Kusto Query Language](https://docs.microsoft.com/en-us/azure/kusto/query/index) (KQL)
* The query is limited to 10,000 characters.  If your query section is longer, then look to reduce the number of characters.  Generally, this is due to including a static list of items used for comparison in the query body. It is recommended that these lists are moved to using a [Watchlist function](https://docs.microsoft.com/en-us/azure/sentinel/watchlists), [custom json/csv](https://github.com/Azure/Azure-Sentinel/blob/master/Detections/MultipleDataSources/ExchangeServerVulnerabilitiesMarch2021IoCs.yaml) with your list or [custom function](https://techcommunity.microsoft.com/t5/azure-sentinel/using-kql-functions-to-speed-up-analysis-in-azure-sentinel/ba-p/712381) with your list.
* The query body must have at least one space in front of each line, we standardized on 2 for ease of reading.
* If you are submitting a query for a datatype that does not have a folder in the Detections folder or Hunting Queries folder, be sure to name the sub-folder that will contain the YAML files the name of the table being queried.
    * For example if your query is against the AzureDevOpsAuditing table, then create a folder named AzureDevOpsAuditing
* Define the human readable names for explicit constants: 
    * let FailedLoginEventID = 4625; 
    * let countThreshold = 6;
* Use of comments to clarify the query is highly recommended.
    * Comments must be on a separate line, not at the end of a query statement line
    * // Removing noisy processes for an environment, adjust as needed
* If you are referencing a parser instead of a table name, then be sure to be clear about this in the description and with a comment next to the parser function reference. The parser must be imported first into the workspace, otherwise these queries will not recognize it as a valid query.
* At least return every available entity field for mapping. See **Entity Mapping** below.
* Sanitize the returned table so that it provides only the necessary properties to investigate further
* No TimeGenerated filter is required when a simple lookback is used across the entire query.  This will be controlled by the queryPeriod value in the YAML.
* If there is baselining or historical comparison, such as comparing today to the previous 7 days, then the query must include a time bounded filter such as | where TimeGenerated >= ago(lookback) as the YAML template does not currently support multiple queryPeriod values.
    * Recommend not using timeframes lower than 1d unless for a very specific reason
    * Not recommended to go over 14 days as performance can be impacted.
* Summarize when needed, if you do be sure to include the time field (usually TimeGenerated) as it is needed in the Entity part.
    * Bring thru both the min() and max() like so - | summarize StartTime = max(TimeGenerated), EndTime = min(TimeGenerated)
    * Use only StartTime and EndTime, do **NOT** assign the fields the names StartTimeUtc or EndTimeUtc as this can conflict with UX preferences by users
    * Additionally, bring thru as many fields as possible to help the user understand the context of the alert.  It is recommended you bring thru at least one of primary entities: Host, Account, IP

<table>
    </thead>
    <tbody>
        <tr>
            <td>Required for Hunting Queries</td>
        </tr>
    </tbody>
</table>

Hunting queries should not include a lookback timeframe unless the query is a join or has a need for a very specific lookback time.  The Hunting blade in Azure Sentinel passes in the lookback time to the query. **Do not** include this type of filter in your queries submitted to the Hunting folder.
``
| where TimeGenerated >= ago(7d)
``
If a lookback time is required as is for [this hunting query](https://github.com/Azure/Azure-Sentinel/blob/master/Hunting%20Queries/SigninLogs/MFAUserBlocked.yaml) then the time values need to be mapped a specific way.

* Implementation example:

  `let starttime = todatetime('{{StartTimeISO}}');`

  `let endtime = todatetime('{{EndTimeISO}}');`

  `let lookback = starttime - 7d;`

## eventGroupingSettings

An alert rule can create a separate alert for each result of the query. For example, a rule that identifies 3rd party alerts in the event steam, may want to create an Azure Sentinel alert record for each source alert.

For single alert for all query results (the default), use
```yaml 
eventGroupingSettings:
  aggregationKind: SingleAlert
```

For an alert per result use:
```yaml 
eventGroupingSettings:
  aggregationKind: AlertPerResult
```

## entityMappings
<table>
    </thead>
    <tbody>
        <tr>
            <td>Required for Detections and recommended for Hunting Queries</td>
        </tr>
    </tbody>
</table>

Mapping is the process of extracting entities from query’s results for later use in features such as the Investigation Graph, Incidents, Bookmarks. 

We now have an old and a new entity mapping method.  During the transition phase, you must still include both.

### Hunting query prefer to include
<table>
    </thead>
    <tbody>
        <tr>
            <td>Can be included, not required but supports common term for time value in the results</td>
        </tr>
    </tbody>
</table>

* timestamp
    * This is generally TimeGenerated

* Implementation examples:
`| extend timestamp = TimeGenerated`
or
`| extend timestamp = StartTime`

### Old Entity mapping method 
<table>
    </thead>
    <tbody>
        <tr>
            <td>Can be included, not required</td>
        </tr>
    </tbody>
</table>

Only one entity of each type can be extracted (per result entry). The extraction is based on the following:

* timestamp
    * This is generally TimeGenerated
* AccountCustomEntity
    * This is generally the Account, AccountName, UserPrincipalName, UserId property depending on the datatype
    * When those are not available, you can substitute SID, AADUserId or other strong identifiers
    * Extracted field is mapped to Account.Name in the standardized Alert Schema
* HostCustomEntity
    * This is generally the Host, Computer, System, Device property depending on the datatype
    * Extracted field is mapped to Host.HostName in the standardized Alert Schema
* IPCustomEntity
    * This is generally the IP, IPAddress, ClientIP, RemoteIP, DestinationIP property depending on the datatype
    * Extracted field is mapped as IP.Address
* URLCustomEntity
    * This is generally the URL, URLClicked, RequestURL, Site_Url, csUriQuery property depending on the datatype
    

At the end of your query, use the following syntax to map the entities for easy Rule creation, example:
<table>
    </thead>
    <tbody>
        <tr>
            <td>For non-Summarized - | extend timestamp = TimeGenerated, HostCustomEntity = Computer, AccountCustomEntity = UserPrincipalName, IPCustomEntity = RemoteIP, URLCustomEntity = URL</td>
        </tr>
        <tr>
            <td>For summarized - | extend timestamp = StartTime, HostCustomEntity = Computer, AccountCustomEntity = UserPrincipalName, IPCustomEntity = RemoteIP, URLCustomEntity = URL</td>
        </tr>
    </tbody>
</table>

### New Entity mapping method
<table>
    </thead>
    <tbody>
        <tr>
            <td>Required</td>
        </tr>
    </tbody>
</table>

Mapping entities now supports Entity Type and Entity Identifier.  The list of entity types and their identifiers can be found [here](https://docs.microsoft.com/en-us/azure/sentinel/entities-reference#entity-types-and-identifiers) (also in the table below).

Add a new section to the YAML template after the Query section for each entity type you want to assign.  At least 1 EntityType is required.

**Note:** The field referenced for **columnName** not required to be the old name mapping.  In the example below **AccountCustomEntity** is used, it could be **SubjectAccount** or **UserPrincipalName**, but it **MUST** be an output from your query.

**Note:** We have special identifier mappings for Account and Host, you can use FullName as the identifier for both of these.  See below example.

#### General format of new entity mapping
```yaml 
entityMappings:
  - entityType: <EntityType>
    fieldMappings:
      - identifier: <V3PropertyName>
        columnName: <ColumnName>
      - identifier: ... # Up to 3 identifiers
  - entityType: ... # Up to 5 entity mappings
```

#### An example of new entity mapping definition
```yaml 
entityMappings:
  - entityType: Account
    fieldMappings:
      - identifier: FullName
        columnName: AccountCustomEntity
  - entityType: Host
    fieldMappings:
      - identifier: FullName
        columnName: HostCustomEntity
  - entityType: IP
    fieldMappings:
      - identifier: Address
        columnName: ClientIP
  - entityType: DNS
    fieldMappings:
      - identifier: DomainName
        columnName: Name
```

#### Limitations and Rules
- Up to 5 entity mappings can be defined per template.
- Up to 3 field mappings (i.e. identifiers) can be defined per entity mapping.
- The ```entityType``` **MUST** match one of the following (case sensitive):
  - Account
  - Host
  - IP
  - Malware
  - File
  - Process
  - CloudApplication
  - DNS
  - AzureResource
  - FileHash
  - RegistryKey
  - RegistryValue
  - SecurityGroup
  - URL
  - Mailbox
  - MailCluster
  - MailMessage
  - SubmissionMail
- The identifiers **MUST** match the property names for the `entityType` as they appear in the following table (case sensitive):
<table class="tg">
<thead>
  <tr>
    <th class="tg-0pky">entityType</th>
    <th class="tg-0pky">Available identifiers</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-0pky">Account</td>
    <td class="tg-0pky">Name, FullName, NTDomain, DnsDomain, UPNSuffix, Sid, AadTenantId, AadUserId, PUID, IsDomainJoined, DisplayName, ObjectGuid</td>
  </tr>
  <tr>
    <td class="tg-0pky">Host</td>
    <td class="tg-0pky">DnsDomain, NTDomain, HostName, FullName, NetBiosName, AzureID, OMSAgentID, OSFamily, OSVersion, IsDomainJoined</td>
  </tr>
  <tr>
    <td class="tg-0pky">IP</td>
    <td class="tg-0pky">Address</td>
  </tr>
  <tr>
    <td class="tg-0pky">Malware</td>
    <td class="tg-0pky">Name, Category</td>
  </tr>
  <tr>
    <td class="tg-0pky">File</td>
    <td class="tg-0pky">Directory, Name</td>
  </tr>
  <tr>
    <td class="tg-0pky">Process</td>
    <td class="tg-0pky">ProcessId, CommandLine, ElevationToken, CreationTimeUtc</td>
  </tr>
  <tr>
    <td class="tg-0pky">CloudApplication</td>
    <td class="tg-0pky">AppId, Name, InstanceName</td>
  </tr>
  <tr>
    <td class="tg-0pky">DNS</td>
    <td class="tg-0pky">DomainName</td>
  </tr>
  <tr>
    <td class="tg-0pky">AzureResource</td>
    <td class="tg-0pky">ResourceId</td>
  </tr>
  <tr>
    <td class="tg-0pky">FileHash</td>
    <td class="tg-0pky">Algorithm, Value</td>
  </tr>
  <tr>
    <td class="tg-0pky">RegistryKey</td>
    <td class="tg-0pky">Hive, Key</td>
  </tr>
  <tr>
    <td class="tg-0pky">RegistryValue</td>
    <td class="tg-0pky">Name, Value, ValueType</td>
  </tr>
  <tr>
    <td class="tg-0pky">SecurityGroup</td>
    <td class="tg-0pky">DistinguishedName, SID, ObjectGuid</td>
  </tr>
  <tr>
    <td class="tg-0pky">URL</td>
    <td class="tg-0pky">Url</td>
  </tr>
  <tr>
    <td class="tg-0pky">Mailbox</td>
    <td class="tg-0pky">MailboxPrimaryAddress, DisplayName, Upn, ExternalDirectoryObjectId, RiskLevel</td>
  </tr>
  <tr>
    <td class="tg-0pky">MailCluster</td>
    <td class="tg-0pky">NetworkMessageIds, CountByDeliveryStatus, CountByThreatType, CountByProtectionStatus, Threats, Query, QueryTime, MailCount, IsVolumeAnomaly, Source, ClusterSourceIdentifier, ClusterSourceType, ClusterQueryStartTime, ClusterQueryEndTime, ClusterGroup</td>
  </tr>
  <tr>
    <td class="tg-0pky">MailMessage</td>
    <td class="tg-0pky">Recipient, Urls, Threats, Sender, P1Sender, P1SenderDisplayName, P1SenderDomain, SenderIP, P2Sender, P2SenderDisplayName, P2SenderDomain, ReceivedDate, NetworkMessageId, InternetMessageId, Subject, BodyFingerprintBin1, BodyFingerprintBin2, BodyFingerprintBin3, BodyFingerprintBin4, BodyFingerprintBin5, AntispamDirection, DeliveryAction, DeliveryLocation, Language, ThreatDetectionMethods</td>
  </tr>
  <tr>
    <td class="tg-0pky">SubmissionMail</td>
    <td class="tg-0pky">NetworkMessageId, Timestamp, Recipient, Sender, SenderIp, Subject, ReportType, SubmissionId, SubmissionDate, Submitter</td>
  </tr>
</tbody>
</table>

A list of all the entity types in Azure Sentinel and their identifiers can be found [here](https://docs.microsoft.com/en-us/azure/sentinel/entities-reference). More info on entities in Azure Sentinel can be found [here](https://docs.microsoft.com/en-us/azure/sentinel/entities-in-azure-sentinel).

## customDetails
<table>
    </thead>
    <tbody>
        <tr>
            <td>Optional</td>
        </tr>
    </tbody>
</table>
Custom Details allow the template to surface event data in the alerts that are constructed from the events, making the event data part of the alert properties. In effect, this gives immediate event content visibility in the created security incidents, enabling triaging, investigating, drawing conclusions, and responding with much greater speed and efficiency. 

Custom Details are defined as a key-value pairs of property name and column name.
More info on Custom Details can be found [here](https://docs.microsoft.com/en-us/azure/sentinel/surface-custom-details-in-alerts).

#### General format of customDetails
```yaml 
customDetails:
  customDetailsProperty1: columnName1
  customDetailsProperty2: columnName2
  ... # Up to 20 custom details
```

#### An example of customDetails definition
```yaml 
customDetails:
  Computers: Computer
  IPs: ComputerIP
```

#### Limitations and Rules
- Up to 20 custom details (i.e. key-value pairs) can be defined per template.


## alertDetailsOverride
<table>
    </thead>
    <tbody>
        <tr>
            <td>Optional</td>
        </tr>
    </tbody>
</table>

Alert Details allow analytic rules to have dynamic values for the Displayed name, Description, Tactics and Severity properties of the alert. By using dynamic alert details, the same rule can generate different incidents, for example with different severity. Also, the information displayed to the analyst can include variable information such as relevant entity names to help the analyst understand the incident faster.

Note the limit on size and number of placeholders for alertDisplayNameFormat and alertDescriptionFormat.

Note that the column name that appears in the curly braces must match the expected column name exactly (without leading or trailing whitespace). For example, {{columnName}} and not {{ columnName }}.

The schema for Dynamic Alert Details:
```yaml
alertDetailsOverride:
  alertDisplayNameFormat: free text with field names embedded using the format {{columnName}} # Up to 256 chars and 3 placeholders
  alertDescriptionFormat: free text with field names embedded using the format  {{columnName}} # Up to 5000 chars and 3 placeholders
  alertTacticsColumnName: dynamicTacticColumnName
  alertSeverityColumnName: dynamicSeverityColumnName
```

An example of Dynamic Alert Details:
```yaml
alertDetailsOverride:
  alertDisplayNameFormat: rule {{columnName1}} display name
  alertDescriptionFormat: rule {{columnName2}} display name
  alertTacticsColumnName: dynamicTactic
  alertSeverityColumnName: dynamicSeverity
```

where columnName1, columnName2, dynamicTactic, and dynamicSeverity are output fields of the scheduled alert query.

## Version
<table>
    </thead>
    <tbody>
        <tr>
            <td>Required for Detections only</td>
        </tr>
    </tbody>
</table>

This is the version of this template.
When customer creates a rule based on a template, sentinel saves the version of the template that this rule was created from. <br>
Then, if a new version of the template is being published, customers will be notified in the UX that a new version is available. <br>
The version is in the format a.b.c, when a is the major version, b is the minor version, and c is a patch.


## Full Examples
https://github.com/Azure/Azure-Sentinel/blob/master/Detections/SigninLogs/FailedLogonToAzurePortal.yaml

https://github.com/Azure/Azure-Sentinel/blob/master/Hunting%20Queries/SecurityEvent/ProcessEntropy.yaml

***
