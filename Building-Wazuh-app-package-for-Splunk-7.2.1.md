## Building Wazuh app package for Splunk 7.2.1

### Requeriments

- Git
- Some tool to compress the package(tar, zip, rar, etc)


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
tar -cf SplunkAppForWazuh.tar SplunkAppForWazuh/
```

4) Now you have a `.tar` package, you can copy and uncompress them into your `{$}/etc/apps`

```
cp {$PACKAGE_PATH}/SplunkAppForWazuh.tar {$SPLUNK_PATH}/etc/apps
tar -xf {$SPLUNK_PATH}/etc/apps/SplunkAppForWazuh.tar
```
5) Restart Splunk and the Wazuh App will be loaded.

```
{$SPLUNK_PATH}/bin/splunk restart
```