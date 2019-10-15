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
Query header format is in [YAML](https://yaml.org/start.html).

Use the [Query Style Guide](https://github.com/Azure/Azure-Sentinel/wiki/Query-Style-Guide) to understand the specifics of fields in the YAML header.

Example YAML header format from a Detection query:


<table class="highlight tab-size js-file-line-container" data-tab-size="8">
      <tr>
        <td id="L1" class="blob-num js-line-number" data-line-number="1"></td>
        <td id="LC1" class="blob-code blob-code-inner js-file-line"><span class="pl-ent">id</span>: <span class="pl-s">a357535e-f722-4afe-b375-cff362b2b376</span></td>
      </tr>
      <tr>
        <td id="L2" class="blob-num js-line-number" data-line-number="2"></td>
        <td id="LC2" class="blob-code blob-code-inner js-file-line"><span class="pl-ent">name</span>: <span class="pl-s">Malformed user agent</span></td>
      </tr>
      <tr>
        <td id="L3" class="blob-num js-line-number" data-line-number="3"></td>
        <td id="LC3" class="blob-code blob-code-inner js-file-line"><span class="pl-ent">description</span>: <span class="pl-s">|</span></td>
      </tr>
      <tr>
        <td id="L4" class="blob-num js-line-number" data-line-number="4"></td>
        <td id="LC4" class="blob-code blob-code-inner js-file-line"><span class="pl-s">  &#39;Malware authors will sometimes hardcode user agent string values when writing the network communication component of their malware.</span></td>
      </tr>
      <tr>
        <td id="L5" class="blob-num js-line-number" data-line-number="5"></td>
        <td id="LC5" class="blob-code blob-code-inner js-file-line"><span class="pl-s">  Malformed user agents can be an indication of such malware.&#39;</span></td>
      </tr>
      <tr>
        <td id="L6" class="blob-num js-line-number" data-line-number="6"></td>
        <td id="LC6" class="blob-code blob-code-inner js-file-line"><span class="pl-s"></span><span class="pl-ent">severity</span>: <span class="pl-s">Medium</span></td>
      </tr>
      <tr>
        <td id="L7" class="blob-num js-line-number" data-line-number="7"></td>
        <td id="LC7" class="blob-code blob-code-inner js-file-line"><span class="pl-ent">requiredDataConnectors</span>:</td>
      </tr>
      <tr>
        <td id="L8" class="blob-num js-line-number" data-line-number="8"></td>
        <td id="LC8" class="blob-code blob-code-inner js-file-line">  - <span class="pl-ent">connectorId</span>: <span class="pl-s">WAF</span></td>
      </tr>
      <tr>
        <td id="L9" class="blob-num js-line-number" data-line-number="9"></td>
        <td id="LC9" class="blob-code blob-code-inner js-file-line">    <span class="pl-ent">dataTypes</span>:</td>
      </tr>
      <tr>
        <td id="L10" class="blob-num js-line-number" data-line-number="10"></td>
        <td id="LC10" class="blob-code blob-code-inner js-file-line">      - <span class="pl-s">AzureDiagnostics</span></td>
      </tr>
      <tr>
        <td id="L11" class="blob-num js-line-number" data-line-number="11"></td>
        <td id="LC11" class="blob-code blob-code-inner js-file-line">  - <span class="pl-ent">connectorId</span>: <span class="pl-s">Office365</span></td>
      </tr>
      <tr>
        <td id="L12" class="blob-num js-line-number" data-line-number="12"></td>
        <td id="LC12" class="blob-code blob-code-inner js-file-line">    <span class="pl-ent">dataTypes</span>:</td>
      </tr>
      <tr>
        <td id="L13" class="blob-num js-line-number" data-line-number="13"></td>
        <td id="LC13" class="blob-code blob-code-inner js-file-line">      - <span class="pl-s">OfficeActivity</span></td>
      </tr>
      <tr>
        <td id="L14" class="blob-num js-line-number" data-line-number="14"></td>
        <td id="LC14" class="blob-code blob-code-inner js-file-line"><span class="pl-ent">queryFrequency</span>: <span class="pl-c1">1d</span></td>
      </tr>
      <tr>
        <td id="L15" class="blob-num js-line-number" data-line-number="15"></td>
        <td id="LC15" class="blob-code blob-code-inner js-file-line"><span class="pl-ent">queryPeriod</span>: <span class="pl-c1">1d</span></td>
      </tr>
      <tr>
        <td id="L16" class="blob-num js-line-number" data-line-number="16"></td>
        <td id="LC16" class="blob-code blob-code-inner js-file-line"><span class="pl-ent">triggerOperator</span>: <span class="pl-s">gt</span></td>
      </tr>
      <tr>
        <td id="L17" class="blob-num js-line-number" data-line-number="17"></td>
        <td id="LC17" class="blob-code blob-code-inner js-file-line"><span class="pl-ent">triggerThreshold</span>: <span class="pl-c1">0</span></td>
      </tr>
      <tr>
        <td id="L18" class="blob-num js-line-number" data-line-number="18"></td>
        <td id="LC18" class="blob-code blob-code-inner js-file-line"><span class="pl-ent">tactics</span>:</td>
      </tr>
      <tr>
        <td id="L19" class="blob-num js-line-number" data-line-number="19"></td>
        <td id="LC19" class="blob-code blob-code-inner js-file-line">  - <span class="pl-s">InitialAccess</span></td>
      </tr>
      <tr>
        <td id="L20" class="blob-num js-line-number" data-line-number="20"></td>
        <td id="LC20" class="blob-code blob-code-inner js-file-line">  - <span class="pl-s">CommandAndControl</span></td>
      </tr>
      <tr>
        <td id="L21" class="blob-num js-line-number" data-line-number="21"></td>
        <td id="LC21" class="blob-code blob-code-inner js-file-line">  - <span class="pl-s">Execution</span></td>
      </tr>
      <tr>
        <td id="L22" class="blob-num js-line-number" data-line-number="22"></td>
        <td id="LC22" class="blob-code blob-code-inner js-file-line"><span class="pl-ent">relevantTechniques</span>:</td>
      </tr>
      <tr>
        <td id="L23" class="blob-num js-line-number" data-line-number="23"></td>
        <td id="LC23" class="blob-code blob-code-inner js-file-line">  - <span class="pl-c1">T1189</span></td>
      </tr>
      <tr>
        <td id="L24" class="blob-num js-line-number" data-line-number="24"></td>
        <td id="LC24" class="blob-code blob-code-inner js-file-line">  - <span class="pl-c1">T1071</span></td>
      </tr>
      <tr>
        <td id="L25" class="blob-num js-line-number" data-line-number="25"></td>
        <td id="LC25" class="blob-code blob-code-inner js-file-line">  - <span class="pl-c1">T1203</span></td>
      </tr>
      <tr>
        <td id="L26" class="blob-num js-line-number" data-line-number="26"></td>
        <td id="LC26" class="blob-code blob-code-inner js-file-line"><span class="pl-ent">query</span>: <span class="pl-s">|</span></td>
      </tr>
</table>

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