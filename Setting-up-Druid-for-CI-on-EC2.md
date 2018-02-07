Unfortunately the process of loading test data onto an external server for CI purposes is a little involved. Follow the steps in each section below to get Druid up and running.

## Launch an EC2 instance

Instance should be at least a large (8GB of RAM and 2 vCPUs) because those are the minimum requirements for Druid. Configure the instance to have ports 8082, 8090, and 22 (for SSH) exposed. Amazon Linux is recommended. Other options can be left as defaults. After the instance is launched, SSH into it and do `sudo yum update` to get latest security patches.

## Make a new unprivileged user

Make a new unprivileged user who will run all the Druid stuff and switch to that account.

```bash
sudo useradd druid
sudo passwd druid <some-complicated-random-password>
su druid
cd ~
```

## Upgrade to Java 8 (If Needed)

Check your Java version with `java -version`. If it's not 8, install Java 8 as follows:

```bash
sudo yum install java-1.8.0-openjdk.x86_64 # or higher; search with yum search java
sudo yum remove java-1.7.0-openjdk
```

After that check `java -version` again to make sure 8 is now installed.


## Set Up Zookeeper

1.  Find the relevant link for the archive for the latest stable edition of Zookeeper at http://zookeeper.apache.org/releases.html#download.
1.  Download & extract the archive:
    ```bash
    wget <archive-link>
    tar -zxvf zookeeper-<version>.tar.gz
    mv zookeeper-<version> zookeeper
    rm zookeeper-<version>.tar.gz
    ```
1.  Create `zookeeper/conf/zoo.cfg` -- see the [Getting Started Guide](http://zookeeper.apache.org/doc/r3.4.6/zookeeperStarted.html) for more details. `nano` should be fine here:
    ```cfg
    tickTime=2000
    dataDir=/home/druid/zookeeper/data
    clientPort=2181
    ```
1.  Start Zookeeper:
    ```bash
    zookeeper/bin/zkServer.sh start 
    zookeeper/bin/zkServer.sh status # to make sure it started correctly. Should say something like "Mode: standalone"
    ```
    If Zookeeper fails to start for some reason, debug it by starting with:
    ```bash
    zookeeper/bin/zkServer.sh start-foreground
    ```
## Set Up Druid.

You can also refer to the [Druid Quickstart Guide](http://druid.io/docs/latest/tutorials/quickstart.html) for more details.

1.  Find the link to download the latest stable version at http://druid.io/downloads.html and copy the link
1.  Download & Extract Druid
    ```bash
    wget <archive-link>
    tar -zxvf druid-<version>-bin.tar.gz 
    mv druid-<version> druid
    rm druid-<version>-bin.tar.gz 
    ```
1.  Create a temp directory for Druid
    ```bash
    mkdir -p druid/var/tmp
    ```
1.  Edit the historical node config file so it will run with enough memory. 
    
    Edit `druid/conf-quickstart/druid/historical/jvm.config` and bump the `-Xmx` setting to `4g` or so
1.  Enable JavaScript

    Edit `druid/conf-quickstart/druid/_common/common.runtime.properties` and add a `druid.javascript.enabled=true` line at the end of the file. (This will no longer be needed once [#6864](https://github.com/metabase/metabase/pull/6864) is merged.)
1.  Launch Druid Processes
    ```bash
    cd druid
    java `cat conf-quickstart/druid/historical/jvm.config | xargs` -cp "conf-quickstart/druid/_common:conf-quickstart/druid/historical:lib/*" io.druid.cli.Main server historical > /dev/null &
    java `cat conf-quickstart/druid/broker/jvm.config | xargs` -cp "conf-quickstart/druid/_common:conf-quickstart/druid/broker:lib/*" io.druid.cli.Main server broker > /dev/null &
    java `cat conf-quickstart/druid/coordinator/jvm.config | xargs` -cp "conf-quickstart/druid/_common:conf-quickstart/druid/coordinator:lib/*" io.druid.cli.Main server coordinator > /dev/null &
    java `cat conf-quickstart/druid/overlord/jvm.config | xargs` -cp "conf-quickstart/druid/_common:conf-quickstart/druid/overlord:lib/*" io.druid.cli.Main server overlord > /dev/null &
    java `cat conf-quickstart/druid/middleManager/jvm.config | xargs` -cp "conf-quickstart/druid/_common:conf-quickstart/druid/middleManager:lib/*" io.druid.cli.Main server middleManager >/dev/null &
    ```
    You can check if things are running with 
    ```bash
    ps -aux | grep java
    ```

## Load the Data
1.  Load `metabase.test.data.druid` in the REPL to generate flattened test data file. Optionally pick a `<filename>`
    ```clojure
    (generate-json-for-batch-ingestion <filename>)
    ```
1.  Upload the data to the EC2 instance with `scp`
    ```bash
    scp -i druid-creds.pem checkins.json ec2-user@ec2-123-1-2-3.compute-1.amazonaws.com:checkins.json
    ```
    This will copy the file to `~/ec2-user`. You'll need to copy it to `~/druid`; the easiest way to do this is to SSH in as `ec2-user` in a separate terminal instance and copy it with `sudo`.
1.  Launch Druid Indexing Task
    ```clojure
    (run-indexing-task <remote-host> 
      :base-dir <dir-where-you-uploaded-file>
      :filename <file>)
    ```
    e.g.
    ```clojure
    (run-indexing-task "http://ec2-52-90-109-199.compute-1.amazonaws.com"
      :base-dir "/home/druid"
      :filename "checkins.json")
    ```
    The task will keep you apprised of its progress until it completes (takes 1-2 minutes)
    You can also keep an eye on things @ `<host>:8090/console.html`
1.  Keep an eye on `<host>:8082/druid/v2/datasources`. (e.g. `http://ec2-52-90-109-199.compute-1.amazonaws.com:8082/druid/v2/datasources`)
    This endpoint will return an empty array until the broker knows about the newly ingested segments. When it returns an array with the string `"checkins"` you're ready to run the tests.
1.  Kill the `overlord` and `middleManager` processes once the data has finished loading, e.g.
    ```bash
    ps -aux | grep overlord # find the overlord PID...
    kill <pid>              # then kill the process
    ```

    Check and make sure the other 3 nodes are still running after doing that 😻 

## Running Tests

You can run tests like 

```bash
ENGINES=h2,druid \
  MB_DRUID_PORT=8082 \
  MB_DRUID_HOST=http://ec2-52-90-109-199.compute-1.amazonaws.com \
  lein test
```

## Restarting Druid

If Amazon or somebody else decides to kill the instance you'll want to restart the server. Here's how to do it:

```bash
# SSH in
ssh -i /path/to/pemfile.pem ec2-user@ec2-52-90-109-199.compute-1.amazonaws.com

# Restart Zookeeper
zookeeper/bin/zkServer.sh start

# Restart Druid processes
cd druid
java `cat conf-quickstart/druid/historical/jvm.config | xargs` -cp "conf-quickstart/druid/_common:conf-quickstart/druid/historical:lib/*" io.druid.cli.Main server historical > /dev/null &
java `cat conf-quickstart/druid/broker/jvm.config | xargs` -cp "conf-quickstart/druid/_common:conf-quickstart/druid/broker:lib/*" io.druid.cli.Main server broker > /dev/null &
java `cat conf-quickstart/druid/coordinator/jvm.config | xargs` -cp "conf-quickstart/druid/_common:conf-quickstart/druid/coordinator:lib/*" io.druid.cli.Main server coordinator > /dev/null &
```

# CI Upgrade History

*  February 6, 2018 - Upgraded to `0.11.0`.
*  April 7, 2017 - Upgraded to `0.9.2`.