# BuildBot Guide for Bob

These contain hints on how to manage the installed buildbot infrastructure would you need to. For starters, it is good to get an overview of what Buildbot is and capabilities (http://trac.buildbot.net/).

## Adding a new administrator

An adminstrator is the person capable of interrupting or forcing builds through the web interface.

```sh
ssh root@bobbot.lab.idiap.ch
cd /idiap/group/torch5spro/buildbot/master/
htpasswd htpasswd <username>
# type password twice
make stop start
```

## Adding a new client

If you need to add a new client to the build infrastructure, here are the steps to follow.

1. Ask for an administrator to add your new slave (with a meaningful name like "macosx-x86_64" for example) at the list of slaves in the `master.cfg` file and assign you a password. At this point, the adminstrator should also make sure to update the build schedule for your machine and the list of builders.

2. Create a directory where the buildbot files and the builds will live. This directory should have a mininum free space of 5 Gb.

3. Create a file like the one bellow, with your buildbot slave configuration. Name it `buildbot.tac` after replacing the necessary elements (indicated by `<...>` markings):

    ```python
    #!/usr/bin/env python
    # vim: set fileencoding=utf-8 filetype=python textwidth=0 :
    
    from twisted.application import service
    from buildslave.bot import BuildSlave
    
    basedir = r'<local build directory root>'
    buildmaster_host = 'bobbot.lab.idiap.ch'
    port = 9989
    slavename = '<your slave name>'
    passwd = '<your slave password>'
    keepalive = 600
    usepty = 0
    umask = 002
    maxdelay = 300
    rotateLength = 1000000
    maxRotatedFiles = None
    
    application = service.Application('buildslave')
    try:
      from twisted.python.logfile import LogFile
      from twisted.python.log import ILogObserver, FileLogObserver
      logfile = LogFile.fromFullPath("twistd.log", rotateLength=rotateLength,
                                     maxRotatedFiles=maxRotatedFiles)
      application.setComponent(ILogObserver, FileLogObserver(logfile).emit)
    except ImportError:
      # probably not yet twisted 8.2.0 and beyond, can't set log yet
      pass
    s = BuildSlave(buildmaster_host, port, slavename, passwd, basedir,
                   keepalive, usepty, umask=umask, maxdelay=maxdelay)
    s.setServiceParent(application)
    ```

4. Prepare the build directory to receive the builds:

    ```sh
    $ vim twistd.hostname #change hostname to appropriate value
    $ vim buildbot.tac #modify values to appropriate values
    $ mkdir <architecture>-debug
    $ mkdir <architecture>-release
    
    $ chmod g+w <architecture>-*
    ```

5. Running the buildbot slave: You have to make sure that your slave is running at all times, **or**, at the times agreed with the buildbot master administrator. Choose one of the options bellow:

    1. On a Linux machine: setup a cronjob (with `crontab -e`). A possible solution is a shell script wrapper:
      
        ```sh
        running=$(ps awwwux | grep twistd | grep python | wc -l)
        if (( ${running} == 0 )); then
          echo "Starting buildbot slave (was not running)..."
          cd $(dirname $0)
          rm -f twistd.pid
          twistd --no_save -y <path to your buildbot.tac file>
          echo "I hope the bot was re-started... Not checking ;-)"
        else
          echo "Buildbot slave is running (not restarting)!"
        fi
        ```

        This script can be run when the machine restarts with these crontab lines (no mails will be sent):

        ```sh
        MAILTO=""
        @reboot <path to your shell script>
        ```
        
    2. On a Mac OSX machine you need to setup launchd as defined here: http://trac.buildbot.net/wiki/UsingLaunchd. This is an example plist file for `launchd` we use at Idiap (based on MacPort standard directories):

        ```xml
        <?xml version="1.0" encoding="UTF-8"?>
        <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
        <plist version="1.0">
        <dict>
	        <key>EnvironmentVariables</key>
        	<dict>
	        	<key>PATH</key>
		        <string>/opt/local/bin:/sbin:/usr/sbin:/bin:/usr/bin</string>
        	</dict>
	        <key>GroupName</key>
        	<string>daemon</string>
	        <key>Label</key>
        	<string>net.buildbot.slave</string>
        	<key>ProgramArguments</key>
        	<array>
        		<string>twistd-2.7</string>
        		<string>--nodaemon</string>
        		<string>-y</string>
        		<string>./buildbot.tac</string>
        	</array>
        	<key>QueueDirectories</key>
        	<array/>
        	<key>RunAtLoad</key>
        	<true/>
        	<key>StandardErrorPath</key>
        	<string>twistd-err.log</string>
        	<key>StandardOutPath</key>
        	<string>twistd.log</string>
        	<key>UserName</key>
        	<string>admin</string>
        	<key>WatchPaths</key>
        	<array/>
        	<key>WorkingDirectory</key>
        	<string>/Users/admin/work/buildbot</string>
        </dict>
        </plist>
        ```

        You can setup `launchd` using graphical applications (e.g. [Lingon](http://www.peterborgapps.com/lingon/)) or by hand. To do it by hand, just copy the above XML snippet to the directory `/Library/LaunchDaemons` with the name `net.buildbot.slave.plist`. Edit it to make sure you get your settings correct (username or directories) and restart the machine. 

        > Note that the account under which the buildbot slave runs should be able to pull the project sources from the github repository. To test you have pull access do the following on your prompt:

        ```sh
        $ ssh -T git@github.com
        ```

        > You will eventually get a prompt to accept the key from github. Just say `yes` to that question. If you are allowed login, github will give you a positive replay and will terminate the session right away:

        ```sh
        Hi <login>! You've successfully authenticated, but GitHub does not provide shell access.
        ```

6. If you plan to install the results of the build, make sure you have the permissions to do so. At Idiap, this normally means belonging to the group `torch5spro`.

## Special github SSH keys

If you need to have special identity keys when checking out of github, you need to create a script that overwrites the default ssh behaviour used by `git`. Something like this will do:

```sh
#!/bin/sh
exec ssh -i "${HOME}/.ssh/pull_key_to_github" -o "StrictHostKeyChecking no" "$@"
```

Make sure that git, through buildbot, will use the above program when ssh'ing github through the `GIT_SSH` environment variable. One possible way is to edit the cronjob script above to include the variable:

```sh
running=$(ps awwwux | grep twistd | grep python | wc -l)
if (( ${running} == 0 )); then
  echo "Starting buildbot slave (was not running)..."
  cd $(dirname $0)
  rm -f twistd.pid
  export GIT_SSH=the_above_script.sh
  twistd --no_save -y <path to your buildbot.tac file>
  echo "I hope the bot was re-started... Not checking ;-)"
else
  echo "Buildbot slave is running (not restarting)!"
fi
```

## Start and stop a virtual machine

To start and stop a virtual machine you should setup a script like this:

```sh
helpmsg="usage: `basename $0` [start|stop|poweroff]"

if [ $# != 1 ]; then
  echo ${helpmsg}
  exit 1
fi

# this is the Virtual Box machine name, change it to 
# whatever you have set in the Virtual Box GUI.
machine="Idiap-32"

if [ "$1" = "start" ]; then
  echo "$0: Starting ${machine}..."
  VBoxManage startvm --type headless "${machine}"
elif [ "$1" = "stop" ]; then
  echo "$0: Stopping ${machine}..."
  VBoxManage controlvm "${machine}" acpipowerbutton
elif [ "$1" = "poweroff" ]; then
  echo "$0: Powering-off ${machine}..."
  VBoxManage controlvm "${machine}" poweroff
else
  echo ${helpmsg}
fi

exit $?
```

Let's say we call this script `/idiap/home/<username>/bin/vbox.sh`. Then we need to hook it up in your crontab using `crontab -e`, like this:

```sh
MAILTO=""
# m h dom mon dow command
30 23 * * * /idiap/home/<username>/bin/vbox.sh start
00 08 * * * /idiap/home/<username>/bin/vbox.sh stop
```

After this last step, you should be all set.