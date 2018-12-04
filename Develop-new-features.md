## Requirements

First of all, you need a working environment composed at least by the next components:

- 1 x Wauh manager
- 1 x Wazuh API
- 1 x Splunk instance
- 1 x Splunk forwarder instance

**Note:** You can use the same instance for Splunk and the Splunk forwarder.

Once you have all your environment working you'll need also the next tools:

- Git

## Setting up Wazuh App for Splunk

In your local machine execute the following commands: 

```
$ git clone https://github.com/wazuh/wazuh-splunk.git -b {$TAG} --single-branch --depth=1
$ cd wazuh-splunk
```

Now you have the Wazuh App for Splunk in your local machine ready to be modified, in the next section we'll see how to send the App to the Splunk instance.

## Using rsync from your host to the development instance

We need to send the modified files of the App each time that we make some change

```
$ rsync -avh ./SplunkAppForWazuh/ root@{$SPLUNK_INSTANCE_UP}:{$SPLUNK_PATH}/etc/apps/SplunkAppForWazuh/
```

If you are using private SSH keys, add this to your rsync command:

```
-e "ssh -i /path/private_key"
```

## Apply changes 

Once you have sent the modified files to the Splunk instance you need restart it to apply the App changes:

```
# {$SPLUNK_PATH}/bin/splunk restart
```
