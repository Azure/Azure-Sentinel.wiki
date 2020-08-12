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
## Installing the Microsoft Log Analytics output plugin for Logstash
Follow the installtion instructions from Azure Sentinel Github Dataconnectors for [microsoft-logstash-output-azure-loganalytics](https://github.com/Azure/Azure-Sentinel/tree/master/DataConnectors/microsoft-logstash-output-azure-loganalytics)

``` 
bin/plugin install microsoft-logstash-output-azure-loganalytics
# or
bin/logstash-plugin install microsoft-logstash-output-azure-loganalytics  (Newer versions of Logstash)
```

## Configuration File Example
Check the example configuration file. You can also find more configuration examples in the Azure Sentinel Community github under [parsers](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/Logstash/)
```
output {
    microsoft-logstash-output-azure-loganalytics {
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

## Ingest custom logs using Microsoft Log Analytics output plugin for Logstash
```
bin/logstash -f config-file.conf
```

## Scalable SYSLOG CEF Collection using Logstash and VMSS
If you are looking for ARM template to do scalable syslog CEF collection using Logstash, refer the DataConnector for more instructions.

[Scalable SYSLOG CEF Collection using Logstash and VMSS](https://github.com/Azure/Azure-Sentinel/tree/master/DataConnectors/Logstash-VMSS)
