# Welcome Threat Hunters!
### Join in the Microsoft SIEM & XDR Community!

_Note: For consistent discovery of OOTB content in-product and on the repo, the OOTB content centralization changes have been extended to the Microsoft Sentinel GitHub repo:_  
* _All OOTB content packaged from content hub solutions is now stored in the GitHub repo's [Solutions folder](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions)._  
* _All standalone OOTB content items will remain in their respective locations._  

_[Learn more about Microsoft sentinel OOTB Content Centralization changes](https://learn.microsoft.com/azure/sentinel/sentinel-content-centralize)_

## What is the Microsoft SIEM and XDR Community?
This is a unified community for Microsoft SIEM, SOAR and XDR products. This community integrates the Microsoft Sentinel and Microsoft 365 Defender products. [Learn more](https://www.microsoft.com/security/business/threat-protection) about the Microsoft SIEM and XDR threat protection story. 

[Microsoft Sentinel](https://docs.microsoft.com/azure/sentinel/overview) is a scalable, cloud-native, **security information event management (SIEM)** and **security orchestration automated response (SOAR)** solution. Microsoft Sentinel delivers intelligent security analytics and threat intelligence across the enterprise, providing a single solution for alert detection, threat visibility, proactive hunting, and threat response. 
Microsoft Sentinel provides a platform for different data sources to come together. Different types of contributions like hunting, detection and investigation queries, automated workflows, visualizations, and much more can be built to use one or many of these data sources. These contributions enable relevant security insights for automated hunting, alerting, incident tracking, investigations and response experiences in Microsoft Sentinel. 

[Microsoft 365 Defender](https://docs.microsoft.com/microsoft-365/security/defender/microsoft-365-defender?view=o365-worldwide) is a unified pre- and post-breach enterprise defense suite that natively coordinates detection, prevention, investigation, and response across endpoints, identities, email, and applications to provide integrated protection against sophisticated attacks. Hunting queries can be built to provide value to Microsoft 365 Defender advanced hunting scenarios and can be used for custom detections as well. 

Microsoft SIEM and XDR Community provides a forum for the community members, aka, **Threat Hunters**, to join in and submit these contributions via GitHub Pull Requests or contribution ideas as GitHub Issues. Hunting queries for Microsoft 365 Defender will provide value to both Microsoft 365 Defender and Microsoft Sentinel products, hence a multiple impact for a single contribution. These contributions can be just based on your idea of the value to enterprise your contribution provides or can be from the GitHub open issues list or even enhancements to existing contributions. Refer to the [Get Started](#Get-Started) section to flow in your submissions and [earn points and cool badges](#Threat-Hunters-Leaderboard)! 

## Why unified community?
Contributing a Microsoft 365 Defender hunting query or a Microsoft Sentinel hunting query for Microsoft 365 Defender benefits both the products. Hence you can get more value out of your contributions with this unified community! If you are a member of both communities, it now easier to contribute to a centralized place. 

## Threat Hunters Leaderboard
The [_**Threat Hunters leaderboard**_](https://aka.ms/sentinelgithubleaderboard) is to recognize you for all your valuable contributions to this GitHub repository! Check out the leaderboard for the current top 20 Threat Hunters. 

To move up the ranks, [submit contributions](#Get-Started) in any of our categories or [file GitHub issues](https://github.com/Azure/Azure-Sentinel/issues/new?assignees=&labels=&template=bug_report.md&title=) and your score will update once the Pull Request is approved for contributions!
### Badges
In addition to the leaderboard points, we have badges that you can level up to. There are three types of badges: Checkpoint badges, Achiever badges and Exclusive badges.
* The Checkpoint badges recognize the number of contributions made
* The Achiever badges are awarded as you progress and explore different contribution areas in Microsoft Sentinel and Microsoft 365 Defender. The list of Achiever badges is as follows:
  * Baby Threat Hunter - Start by making a few contributions
  * Threat Hunter on a roll -  Make multiple contributions in a short time span
  * Bug Hunter - Excel at [Hunting query](https://github.com/Azure/Azure-Sentinel/wiki/Contribute-to-Sentinel-GitHub-Community-of-Queries) submissions
  * Renaissance coder - Excel at all the contribution areas in Microsoft Sentinel
  * Teach Yoda - Submit good suggestions on how we can improve Microsoft Sentinel and Microsoft 365 Defender
  * Soaring in the Cloud - Microsoft Sentinel [data connector](https://aka.ms/sentinelgithubdataconnectors) master
* The Exclusive badges come out spontaneously and are available for a limited time - Keep an eye out for special Exclusive badges!

## Get started now
You can contribute any of the following to enhance Microsoft Sentinel and Microsoft 365 Defender end-to-end customer experiences. Mash up multiple Microsoft Sentinel data sources for enriched experiences. 

### What can you contribute and how can you create contributions?
The table in this section outlines the following information for each contribution type to get started. 
* Value the specific contribution provides in Microsoft Sentinel and / or Microsoft 365 Defender
* Link to relevant product feature documentation that details the experience the contribution will enable 
* Link to contribution guidance to help get you started on building out your contribution
* Additional resources to assist you in developing and validating your contributions

| **Contribution**   | **Enables…** | **Get Started Links** | **Additional Resources** |
|:--------------------|:-------------|:----------------------|:-------------------------|
| Solutions| deliver product/domain/industry vertical value | [Product Documentation](https://aka.ms/azuresentinelsolutionsdoc)  <br> [Contribution Guidance](https://aka.ms/sentinelsolutionsbuildguide) | [Partner Center](https://docs.microsoft.com/partner-center/overview)  <br> [Azure Marketplace](https://azuremarketplace.microsoft.com/marketplace/) |  
| Playbook | setting up automated procedures while responding to threats | [Product Documentation](https://docs.microsoft.com/azure/sentinel/tutorial-respond-threats-playbook) <br> [Contribution Guidance](https://aka.ms/sentinelgithubplaybooks) | [Create Azure Logic Apps playbooks](https://docs.microsoft.com/azure/logic-apps/quickstart-create-first-logic-app-workflow)  |
| Workbook | data insights and monitoring with visualizations  | [Product Documentation](https://docs.microsoft.com/azure/sentinel/tutorial-monitor-your-data) <br>  [Contribution Guidance](https://aka.ms/sentinelgithubworkbooks) | [Create Azure Monitor Workbooks](https://docs.microsoft.com/azure/azure-monitor/app/usage-workbooks) |
| Hunting | quick start security threat hunting capabilities with queries   | [SIEM Product Documentation](https://docs.microsoft.com/azure/sentinel/hunting) <br> [XDR Product Documentation](https://docs.microsoft.com/microsoft-365/security/defender/advanced-hunting-overview?view=o365-worldwide) <br> [Contribution Guidance](https://github.com/Azure/Azure-Sentinel/wiki/Contribute-to-the-Community-of-Queries) | [Query style guide](https://github.com/Azure/Azure-Sentinel/wiki/Query-Style-Guide) <br>  [Tips ‘n tricks](https://github.com/Azure/Azure-Sentinel/wiki/Gotcha%27s-when-building-queries)  <br>  [Kusto Query Language(KQL)](https://docs.microsoft.com/azure/kusto/query/index) |
| Notebook | advanced hunting capabilities using Jupyter / Azure Notebooks  | [Product Documentation](https://docs.microsoft.com/azure/sentinel/notebooks) <br> [Contribution Guidance](https://aka.ms/sentinelgithubnotebooks) | [Create Azure Notebooks](https://docs.microsoft.com/azure/notebooks/quickstart-create-share-jupyter-notebook) <br>  [Jupyter Notebooks](https://jupyter.org/) <br> [Jupyter NbViewer](https://nbviewer.jupyter.org/github/Azure/Azure-Sentinel/tree/master/Notebooks/Sample-Notebooks/) <br> [IPython guidance](https://ipython.readthedocs.io/en/stable/) <br>  [MSTICPY  tools](https://msticpy.readthedocs.io/en/latest/overview.html)  |
| Analytic Rule Template  | customized alert generation and automated incident creation with queries  | [Product Documentation](https://docs.microsoft.com/azure/sentinel/tutorial-detect-threats-built-in)  [Contribution Guidance](https://github.com/Azure/Azure-Sentinel/wiki/Contribute-to-the-Community-of-Queries) | [Query style guide](https://github.com/Azure/Azure-Sentinel/wiki/Query-Style-Guide) <br>  [Tips ‘n tricks](https://github.com/Azure/Azure-Sentinel/wiki/Gotcha%27s-when-building-queries)  <br>  [Kusto Query Language(KQL)](https://docs.microsoft.com/azure/kusto/query/index) |
| Parsers  | customized parsers for data types  | [Contribution Guidance](https://github.com/Azure/Azure-Sentinel/wiki/Contribute-to-the-Community-of-Queries#example-parser) | [Query style guide](https://github.com/Azure/Azure-Sentinel/wiki/Query-Style-Guide) <br>  [Tips ‘n tricks](https://github.com/Azure/Azure-Sentinel/wiki/Gotcha%27s-when-building-queries)  <br>  [Kusto Query Language(KQL)](https://docs.microsoft.com/azure/kusto/query/index) |
| Investigation Graph  | full investigation scope discoverability with queries  | [Product Documentation](https://docs.microsoft.com/azure/sentinel/tutorial-investigate-cases) <br> [Contribution Guidance](https://github.com/Azure/Azure-Sentinel/wiki/Contribute-to-the-Community-of-Queries) | [Query style guide](https://github.com/Azure/Azure-Sentinel/wiki/Query-Style-Guide) <br>  [Tips ‘n tricks](https://github.com/Azure/Azure-Sentinel/wiki/Gotcha%27s-when-building-queries)  <br>  [Kusto Query Language(KQL)](https://docs.microsoft.com/azure/kusto/query/index) |
| Data Connectors | collect data at cloud scale across all users, devices, applications, and infrastructure, both on-premises and in multiple clouds | [Product Documentation](https://docs.microsoft.com/en-us/azure/sentinel/connect-data-sources) <br> [Contribution Guidance](https://aka.ms/sentinelgithubdataconnectors) | [Common Event Format (CEF) based connections](https://docs.microsoft.com/en-us/azure/sentinel/connect-common-event-format)  |

### Test your contribution
Functionally validate whether your contribution works by trying it out in Microsoft Sentinel. If it's a Microsoft 365 Defender hunting query, try out in both Microsoft Sentinel and Microsoft 365 Defender products. The respective product documentation linked above will provide information on how your contribution can be consumed in Azure Sentinel and Microsoft 365 Defender (as applies). Besides this, at the time of submitting your Pull Request, automatic GitHub validations using [Azure Pipelines](https://docs.microsoft.com/azure/devops/pipelines/get-started/what-is-azure-pipelines?view=azure-devops) is enabled on this repository for basic syntactical checks of the contributions. Follow the [test guidance](https://aka.ms/sentinelgithubtestguidance) to add any additional tests needed to validate specific scenarios for your contributions as needed. 

### Submit your contribution
After you have developed and tested your contribution works as expected, follow the [general contribution guidelines](https://aka.ms/sentinelgithubcontributionguidelines) to open a Pull Request to submit your contribution. We will review your submission prior to merging your PR within 7 days.  

## Resources
### Questions or Feedback
We value your feedback. Here are some channels to help surface your questions or feedback:
1. General product specific Q&A – Join in the [Microsoft Sentinel Tech Community conversations](https://techcommunity.microsoft.com/t5/Azure-Sentinel/bd-p/AzureSentinel) and [Microsoft 365 Defender Tech community conversations](https://techcommunity.microsoft.com/t5/microsoft-365-defender/bd-p/MicrosoftThreatProtection)
1. Product specific feature requests – Upvote or post new on [Microsoft Sentinel user voice](https://aka.ms/sentinel/uservoice)
1. Product specific bugs - File a [Microsoft Sentinel support ticket](https://azure.microsoft.com/support/options/) or Microsoft 365 Defender support ticket as applicable to the product.
1. Report content you'd like to see in this repo or bugs for content in this repo / contribution bugs – File a GitHub Issue using [Bug template](https://github.com/Azure/Azure-Sentinel/issues/new?assignees=&labels=&template=bug_report.md&title=)
1. General feedback on community, content and contribution process – File a GitHub Issue using [Feature Request template](https://github.com/Azure/Azure-Sentinel/issues/new?assignees=&labels=&template=feature_request.md&title=)

We can connect on these Social Media channels as well:

Unified SIEM-XDR channel 
* [Twitter](https://twitter.com/MSThreatProtect)

For Microsoft Sentinel (SIEM and SOAR)
* [Tech Community Blogs](https://techcommunity.microsoft.com/t5/microsoft-sentinel-blog/bg-p/MicrosoftSentinelBlog)
* [LinkedIn](https://www.linkedin.com/feed/hashtag/azuresentinel/)
* [Medium](https://medium.com/search?q=Azure%20Sentinel)

For Microsoft 365 Defender (XDR)
* [Tech Community Blogs](https://techcommunity.microsoft.com/t5/microsoft-365-defender-blog/bg-p/MicrosoftThreatProtectionBlog)

