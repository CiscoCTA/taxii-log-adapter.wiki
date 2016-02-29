### Upgrading CTA Feed Versions

CTA TAXII Service supports different versions of the same TAXII feed (usually distinguished by a suffix, for example _v0, _v1, etc). New versions usually add STIX content to the specific feed. 

If you are already consuming a TAXII feed using taxii-log-adapter and decide to upgrade it to a newer version
you need to follow the following steps:

1. Stop taxii-log-adapter (if it's running periodically)
2. Backup taxii-status.xml
3. Edit application.yml or feed-names.txt file and change version of selected feed(s) to a higher version
4. Edit taxii-status.xml file, find the line with selected feed(s) and change the name attribute to the newer version of the feed (note: TAXII feed names are case sensitive in taxii-status.xml)
5. Make sure you have the latest [taxii-log-adapter.jar](https://github.com/CiscoCTA/taxii-log-adapter/releases)
6. Make sure you have the latest XSL file in your config directory for your SIEM
    * for Splunk (JSON): [latest stix2json.xsl] (https://raw.githubusercontent.com/CiscoCTA/taxii-log-adapter/master/config/stix2json.xsl)
    * for ArcSight (CEF):  [latest stix2cef.xsl] (https://raw.githubusercontent.com/CiscoCTA/taxii-log-adapter/master/config/stix2cef.xsl)
7. Start taxii-log-adapter and verify that everything works correctly (check log files)

In case there will be some errors you can do the following steps to go back to original version(s).

1. Stop taxii-log-adapter
2. Replace taxii-status.xml with the original backed up version
3. Change feed versions in application.yml or feed-names.txt file to original versions
4. Start taxii-log-adapter

