### Requeriments

- Git
- Some tool to compress the Wazuh App into a `.tar.gz`


### Get Wazuh App for Splunk

1) Clone the wazuh-splunk repository.

```
$ git clone https://github.com/wazuh/wazuh-splunk.git
```

2) Select the branch that you want.

```
$ cd wazuh-splunk
$ git checkout {$BRANCH}
```

3) Compress `SplunkAppForWazuh` directory.

```
$ tar -czf SplunkAppForWazuh.tar.gz SplunkAppForWazuh/
```

4) Now you have a `.tar.gz` package, you can install the app executing the following commands:

```
# {$SPLUNK_PATH}/bin/splunk install app {$APP_PATH}/etc/apps/SplunkAppForWazuh.tar.gz
```

This step requires your Splunk credentials:

```
Splunk username: {$YOUR_USER}
Password: {$YOUR_PASSWORD}
App '{$SPLUNK_PATH}/etc/apps/SplunkAppForWazuh.tar.gz' installed
You need to restart the Splunk Server (splunkd) for your changes to take effect.
```

5) Finally, you need to restart Splunk and the App will be loaded:

```
# {$SPLUNK_PATH}/bin/splunk restart
```
