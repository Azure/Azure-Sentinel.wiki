Have a great idea for a hunting, investigation, detection query that can be shared with the Sentinel Community? Want that to be brought directly into the Azure Sentinel Service for direct customer use?

## Well, let’s get started.

**First**, what’s your idea and is there a similar query already in place. 
* Check the current GitHub repo to see what’s there. 
* Review Current [GitHub queries and parsers](https://github.com/Azure/Azure-Sentinel).

**Next**,
* Is your idea new? **Great** add it in!
* Is your idea an improvement of an existing query? **Amazing**, submit changes!
* Is your idea similar, but slightly different? ****Excellent****, copy an existing query and change it to meet your needs.
* Point is, the community is flexible, it can be simple queries to complex queries to custom data set queries. We want all security experts to contribute their knowledge and experience from investigations and hunting done on-prem and in the cloud.

## Now onto the **How**

### Create a query you want to share using these guidelines:
* Query header format is in [YAML](https://yaml.org/start.html).
* Use the [Query Style Guide](https://github.com/Azure/Azure-Sentinel/wiki/Query-Style-Guide) to understand the specifics of fields in the YAML header.
* For Detections, be sure to include the new **```entityMappings```** section at the bottom otherwise DetectionTemplateStructureValidationTests will fail.
* Example YAML schema and format from a Detection query:
```yaml
id: 80da0a8f-cfe1-4cd0-a895-8bc1771a720e
name: Security Event log cleared
description: |
  'Checks for event id 1102 which indicates the security event log was cleared. 
  It uses Event Source Name "Microsoft-Windows-Eventlog" to avoid generating false positives from other sources, like AD FS servers for instance.'
severity: Medium
requiredDataConnectors:
  - connectorId: SecurityEvents
    dataTypes:
      - SecurityEvent
queryFrequency: 1d
queryPeriod: 1d
triggerOperator: gt
triggerThreshold: 0
tactics:
  - DefenseEvasion
relevantTechniques:
  - T1107
query: |
  let timeframe = 1d;
  SecurityEvent
  | where TimeGenerated >= ago(timeframe)
  | where EventID == 1102 and EventSourceName == "Microsoft-Windows-Eventlog" 
  | summarize StartTimeUtc = min(TimeGenerated), EndTimeUtc = max(TimeGenerated), EventCount = count() by Computer, Account, EventID, Activity
  | extend timestamp = StartTimeUtc, AccountCustomEntity = Account, HostCustomEntity = Computer
entityMappings:
  - entityType: Account
    fieldMappings:
      - identifier: FullName
        columnName: AccountCustomEntity
  - entityType: Host
    fieldMappings:
      - identifier: FullName
        columnName: HostCustomEntity
```
* Example YAML schema and format from a Hunting query:
```yaml
id: d0f13bb9-e713-4f89-b610-1806326a1dea
name: Summary of user logons by logon type
description: |
  'Comparing succesful and nonsuccessful logon attempts can be used to identify attempts to move laterally within the 
  environment with the intention of discovering credentials and sensitive data.'
requiredDataConnectors:
  - connectorId: SecurityEvents
    dataTypes:
      - SecurityEvent
tactics:
  - CredentialAccess
  - LateralMovement
relevantTechniques:
  - T1110
query: |
  let timeframe = 1d;
  SecurityEvent
  | where TimeGenerated >= ago(timeframe)
  | where EventID in (4624, 4625)
  | where AccountType == 'User' 
  | summarize StartTimeUtc = min(TimeGenerated), EndTimeUtc = max(TimeGenerated), Amount = count() by LogonTypeName
  | extend timestamp = StartTimeUtc
```

## Add in your new or updated query to GitHub
Brand new or update to a query via these methods:
* Submit for review directly on GitHub website 
    * Browse to the folder you want to upload your file to
    * Choose Upload Files and browse to your YAML file. 
    * You will be required to create your own branch and then submit the Pull Request for review.
* Use [GitHub Desktop](https://help.github.com/en/desktop/getting-started-with-github-desktop) or [Visual Studio](https://visualstudio.microsoft.com/vs/) or [VSCode](https://code.visualstudio.com/?wt.mc_id=DX_841432)
    * Clone the repo
    * Create your own branch
    * Do your additions/updates in GitHub Desktop 
    * Push your changes to GitHub

## Pull Request
* After you push your changes, you will need to submit the [PR](https://github.com/Azure/Azure-Sentinel/pulls)
* After submission, check the [Pull Request](https://github.com/Azure/Azure-Sentinel/pulls) for comments
* Make changes as suggested and update your branch or explain why no change is needed. Resolve the comment when done.
* If your Pull Request does not get approved within 7 days, please post to the Issues section.

## Validation failures
If your PR has validation failures, the most common are referenced in the code landing page [Readme.md](https://github.com/Azure/Azure-Sentinel#pull-request)