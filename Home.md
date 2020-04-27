# Welcome Threat Hunters!
### Join in the Azure Sentinel Community

## What is the Azure Sentinel Community?
[Azure Sentinel](https://docs.microsoft.com/azure/sentinel/overview) is a scalable, cloud-native, **security information event management (SIEM)** and **security orchestration automated response (SOAR)** solution. Azure Sentinel delivers intelligent security analytics and threat intelligence across the enterprise, providing a single solution for alert detection, threat visibility, proactive hunting, and threat response. 
Azure Sentinel provides a platform for different data sources to come together. Different types of contributions like hunting, detection and investigation queries, automated workflows, visualizations, and much more can be built to use one or many of these data sources. These contributions enable relevant security insights for automated hunting, alerting, incident tracking, investigations and response experiences in Azure Sentinel.  
Azure Sentinel Community provides a forum for the community members, aka, **Threat Hunters**, to join in and submit these contributions via GitHub Pull Requests or contribution ideas as GitHub Issues. These contributions can be just based on your idea of the value to enterprise your contribution provides or can be from the GitHub open issues list or even enhancements to existing contributions. Refer to the [Get Started](#Get-Started) section to start flowing in your submissions!

## Get Started
You can contribute any of the following to enhance Azure Sentinel end-to-end customer experiences. Mash up multiple Azure Sentinel data sources for enriched experiences.

### What can you contribute and how can you create contributions?
The table in this section outlines the following information for each contribution type to get started. 
* Value the specific contribution provides in Azure Sentinel
* Link to relevant product feature documentation that details the experience the contribution will enable 
* Link to contribution guidance to help get you started on building out your contribution
* Additional resources to assist you in developing and validating your contributions

| **Contribution**   | **Enables…** | **Get Started Links** | **Additional Resources** |
|:--------------------|:-------------|:----------------------|:-------------------------|
| Playbook | setting up automated procedures while responding to threats | [Product Documentation](https://docs.microsoft.com/azure/sentinel/tutorial-respond-threats-playbook) <br> [Contribution Guidance](https://aka.ms/sentinelgithubplaybooks) | [Create Azure Logic Apps playbooks](https://docs.microsoft.com/azure/logic-apps/quickstart-create-first-logic-app-workflow)  |
| Workbook | data insights and monitoring with visualizations  | [Product Documentation](https://docs.microsoft.com/azure/sentinel/tutorial-monitor-your-data) <br>  [Contribution Guidance](https://aka.ms/sentinelgithubworkbooks) | [Create Azure Monitor Workbooks](https://docs.microsoft.com/azure/azure-monitor/app/usage-workbooks) |
| Hunting | quick start security threat hunting capabilities with queries   | [Product Documentation](https://docs.microsoft.com/azure/sentinel/hunting) <br> [Contribution Guidance](https://github.com/Azure/Azure-Sentinel/wiki/Contribute-to-Sentinel-GitHub-Community-of-Queries) | [Query style guide](https://github.com/Azure/Azure-Sentinel/wiki/Query-Style-Guide) <br>  [Tips ‘n tricks](https://github.com/Azure/Azure-Sentinel/wiki/Gotcha%27s-when-building-queries)  <br>  [Kusto Query Language(KQL)](https://docs.microsoft.com/azure/kusto/query/index) |
| Notebook | advanced hunting capabilities using Jupyter / Azure Notebooks  | [Product Documentation](https://docs.microsoft.com/azure/sentinel/notebooks) <br> [Contribution Guidance](https://aka.ms/sentinelgithubnotebooks) | [Create Azure Notebooks](https://docs.microsoft.com/azure/notebooks/quickstart-create-share-jupyter-notebook) <br>  [Jupyter Notebooks](https://jupyter.org/) <br> [Jupyter NbViewer](https://nbviewer.jupyter.org/github/Azure/Azure-Sentinel/tree/master/Notebooks/Sample-Notebooks/) <br> [IPython guidance](https://ipython.readthedocs.io/en/stable/) <br>  [MSTICPY  tools](https://msticpy.readthedocs.io/en/latest/overview.html)  |
| Analytic Rule Template  | customized alert generation and automated incident creation with queries  | [Product Documentation](https://docs.microsoft.com/azure/sentinel/tutorial-detect-threats-built-in)  [Contribution Guidance](https://github.com/Azure/Azure-Sentinel/wiki/Contribute-to-Sentinel-GitHub-Community-of-Queries) | [Query style guide](https://github.com/Azure/Azure-Sentinel/wiki/Query-Style-Guide) <br>  [Tips ‘n tricks](https://github.com/Azure/Azure-Sentinel/wiki/Gotcha%27s-when-building-queries)  <br>  [Kusto Query Language(KQL)](https://docs.microsoft.com/azure/kusto/query/index) |
| Investigation Graph  | full investigation scope discoverability with queries  | [Product Documentation](https://docs.microsoft.com/azure/sentinel/tutorial-investigate-cases) <br> [Contribution Guidance](https://github.com/Azure/Azure-Sentinel/wiki/Contribute-to-Sentinel-GitHub-Community-of-Queries) | [Query style guide](https://github.com/Azure/Azure-Sentinel/wiki/Query-Style-Guide) <br>  [Tips ‘n tricks](https://github.com/Azure/Azure-Sentinel/wiki/Gotcha%27s-when-building-queries)  <br>  [Kusto Query Language(KQL)](https://docs.microsoft.com/azure/kusto/query/index) |
| Data Connectors | collect data at cloud scale across all users, devices, applications, and infrastructure, both on-premises and in multiple clouds | [Product Documentation](https://docs.microsoft.com/en-us/azure/sentinel/connect-data-sources) <br> [Contribution Guidance](https://aka.ms/sentinelgithubdataconnectors) | [Common Event Format (CEF) based connections](https://docs.microsoft.com/en-us/azure/sentinel/connect-common-event-format)  |

### Test your contribution
Functionally validate whether your contribution works by trying it out in Azure Sentinel. The respective product documentation linked above will provide information on how your contribution can be consumed in Azure Sentinel. Besides this, at the time of submitting your Pull Request, automatic GitHub validations using [Azure Pipelines](https://docs.microsoft.com/azure/devops/pipelines/get-started/what-is-azure-pipelines?view=azure-devops) is enabled on this repository for basic syntactical checks of the contributions. Follow the [test guidance](https://aka.ms/sentinelgithubtestguidance) to add any additional tests needed to validate specific scenarios for your contributions as needed. 

### Submit your contribution
After you have developed and tested your contribution works as expected, follow the [general contribution guidelines for Azure Sentinel](https://aka.ms/sentinelgithubcontributionguidelines) to open a Pull Request to submit your contribution. We will review your submission prior to merging your PR within 7 days.  

## Rewards Program
We are announcing a special program for our Threat Hunters community, featuring:
* Rewards from $250 up to $1000 for a [variety of contributions](https://aka.ms/sentinelrewardswishlist). The first submission that meets the requirements gets the reward. Rewards are subject to [Microsoft terms and conditions](https://aka.ms/sentinelrewardsterms). 
   * We will publish a [wish list of contributions](https://aka.ms/sentinelrewardswishlist) (wish list) with requirements on a periodic basis with associated Rewards for each of these items ranging from $250 to $1000.   
   * Each item on the wish list will be on the Azure Sentinel GitHub repository as GitHub Issue and labelled as "Reward Wish List Item" with the associated Reward amount for that contribution, for example, "Reward:$500".
   * Follow these steps to start your contributions.
      * **Choose** any item from the wish list 
      * **Develop** and **test** the contribution per the requirements specified for that item
      * **Submit** the contribution per the [Azure Sentinel contribution guidelines](https://aka.ms/sentinelgithubcontributionguidelines) as a GitHub Pull Request. 
      * **Remember** to associate the GitHub Issue to the GitHub Pull Request of the submission to be eligible for Rewards. 
   * To provide you visibility on specific Wish list items we will label these items as follows. You can choose to [subscribe to specific issues](https://help.github.com/en/github/receiving-notifications-about-activity-on-github/subscribing-to-and-unsubscribing-from-notifications) to be updated on changes to these wish list items.
      * "**Reward:Submissions Received**" to indicate that the Wish list item has at least one submission received
      * "**Reward:Review in Progress**" to indicate we are reviewing submissions
      * "**Reward:Wish List Item Delivered**" to indicate the first eligible contribution has been identified and item is removed from the [wish list](https://aka.ms/sentinelrewardswishlist)
   * Feel free to contribute your idea to the wish list by filing a [GitHub Feature Request template](https://github.com/Azure/Azure-Sentinel/issues/new?assignees=&labels=&template=feature_request.md&title=)
* Recognition of top community contributors on [GitHub](https://aka.ms/sentinelpageoffame), in blog posts, and Tweets.


## Resources
We value your feedback. Here are some channels to help surface your questions or feedback:
1. General product specific Q&A – Join in the [Azure Sentinel Tech Community conversations](https://techcommunity.microsoft.com/t5/Azure-Sentinel/bd-p/AzureSentinel)
1. Product specific feature requests – Upvote or post new on [Azure Sentinel user voice](https://feedback.azure.com/forums/920458-azure-sentinel)
1. Product specific bugs - File an [Azure Sentinel support ticket](https://azure.microsoft.com/support/options/) 
1. Report content you'd like to see in this repo or bugs for content in this repo / contribution bugs – File a GitHub Issue using [Bug template](https://github.com/Azure/Azure-Sentinel/issues/new?assignees=&labels=&template=bug_report.md&title=)
1. General feedback on community, content and contribution process – File a GitHub Issue using [Feature Request template](https://github.com/Azure/Azure-Sentinel/issues/new?assignees=&labels=&template=feature_request.md&title=)

We can connect on these Social Media channels as well:
* [Tech Community Blogs](https://techcommunity.microsoft.com/t5/Azure-Sentinel/bg-p/AzureSentinelBlog)
* [LinkedIn](https://www.linkedin.com/feed/hashtag/azuresentinel/)
* [Medium](https://medium.com/search?q=Azure%20Sentinel)
* [Twitter](https://twitter.com/hashtag/AzureSentinel)

