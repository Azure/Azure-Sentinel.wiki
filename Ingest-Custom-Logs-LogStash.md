## <span style="color:red"> Warning: The below logstash plug-in is not officially supported by Microsoft. Please reach out to AzureSentinel@microsoft team to get more information about private-preview plugin and updated instructions. </span>

## Installing Logstash
Follow the Official [Installing Logstash](https://www.elastic.co/guide/en/logstash/current/installing-logstash.html#installing-logstash) instructions.
 - Install Java
 ```bash
 sudo apt-get install default-jre
 ```
 - Download and install the Public Signing Key
 ```bash
 wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
 ```

- Run sudo apt-get update. You can install it with:
```bash
sudo apt-get update && sudo apt-get install logstash
```
## Installing the Azure Log Analytics output plugin for Logstash
Follow the installtion instructions from github for [logstash-output--azure_loganalytics](https://github.com/yokawasa/logstash-output-azure_loganalytics#installation)

``` 
bin/plugin install logstash-output-azure_loganalytics
# or
bin/logstash-plugin install logstash-output-azure_loganalytics  (Newer versions of Logstash)
```

## Configuration File Example
Check the example configuration file. You can also find more configuration examples in the Azure Sentinel Community github under [parsers](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/Logstash/)
```
output {
    azure_loganalytics {
        customer_id => "<OMS WORKSPACE ID>"
        shared_key => "<CLIENT AUTH KEY>"
        log_type => "<LOG TYPE NAME>"
        key_names  => ['key1','key2','key3'..] ## list of Key names
        key_types => {'key1'=> 'string' 'key2'=>'double' 'key3'=>'boolean' .. }
        flush_items => <FLUSH_ITEMS_NUM>
        flush_interval_time => <FLUSH INTERVAL TIME(sec)>
    }
}
```

## Ingest custom logs using Azure Log Analytics output plugin for Logstash
```
bin/logstash -f config-file.conf
```
