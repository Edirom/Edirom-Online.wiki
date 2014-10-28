# Installing components on OS X

This step-by-step guide reflects the installation of the needed components on a Mac with **OS X 10.9.5** Mavericks with **OS X Server 3.2.2**. Installation on OS X clients without the OS X Server App slightly varies when it comes to the configuration of Apache 2.

## Preparing your system

Perform all needed system updates and install Java. Until OS X 10.9 Apple provided its own Java (1.6) implementation as an optional installation aside the newer Java releases by Oracle (1.7/1.8). From OS X 10.10 onwards you are quided to the Oracle Java download pages (https://www.java.com/de/download/). Nevertheless which version of OS X you are using, please make sure to have the most current release of Java installed.

## Install and configure eXist-db

Download the installer. As we are installing Edirom-Online on a (probably "headless") Server we take the JAR-file of the current stable release: http://sourceforge.net/projects/exist/files/Stable/.

Create the folder `/Library/eXist` and install eXist-db into it by following the instructions for headless installation in the eXist-db [Documentation](http://exist-db.org/exist/apps/doc/documentation.xml) section [Advanced Installation Methods](http://exist-db.org/exist/apps/doc/advanced-installation.xml#headless). To start eXist-db at system startup automatically it is important to run the command
`sudo /Library/eXist/tools/wrapper/bin/exist.sh install` after installation. This will create and load an LaunchDaemon named `org.tanukisoftware.wrapper.eXist.db.plist` in `/Library/LaunchDaemons`.

Create a daemon user _eXist_ which will be responsible for running eXist-db. You can do this manually in the _User_ section of _System Preferences_. A more convenient possibility is to use a script provided [here](http://serverfault.com/a/532860) (see instructions there). This will create an appropriate OS X daemon user which won't appear in the list of users shown in the GUI.

You can now tell your system to execute eXist-db as user _eXist_:

* Unload the LaunchDaemon: `sudo launchctl unload -w /Library/LaunchDaemons/org.tanukisoftware.wrapper.eXist-db.plist`

* Change permissions on /Library/eXist: `sudo chown -R _exist:_exist /Library/eXist`

* Edit the LaunchDaemon (`sudo nano /Library/LaunchDaemons/org.tanukisoftware.wrapper.eXist-db.plist`) and insert the key _UserName_ and the string __exist_. The complete plist file is shown here:

		<?xml version="1.0" encoding="UTF-8"?>
		<!DOCTYPE plist PUBLIC "-//Apple Computer//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
		<plist version="1.0">
			<dict>
				<key>Label</key>
				<string>org.tanukisoftware.wrapper.eXist-db</string>
				<key>ProgramArguments</key>
				<array>
					<string>/Library/eXist/tools/wrapper/bin/./exist.sh</string>
					<string>launchdinternal</string>
				</array>
				<key>UserName</key>
				<string>_exist</string>
				<key>OnDemand</key>
				<true/>
				<key>RunAtLoad</key>
				<true/>
			</dict>
		</plist>

* Make sure that _root_ is still the owner of the plist file: `sudo chown root:wheel /Library/LaunchDaemons/org.tanukisoftware.wrapper.eXist-db.plist`. Otherwise the LaunchDaemon won't load on system boot.

* Load the LaunchDaemon: `sudo launchctl load -w /Library/LaunchDaemons/org.tanukisoftware.wrapper.eXist-db.plist`.

You can test your configuration by opening _http://[localhost or IP]:8080_ in your Browser. You should now see the eXist-db dashboard.

Optional: You can change the port on which eXist-db respectively the underlying Jetty Application Server ist listening. Open `/Library(eXist/tools/jetty/etc/jetty.xml` and change the value of _jetty.port_ to the desired value in line 38:
		
		<Set name="port"><SystemProperty name="jetty.port" default="8080"/></Set>
		
See also the section [Troubleshooting – Port Conflicts](http://exist-db.org/exist/apps/doc/troubleshooting.xml#port-conflicts) in the eXist-db Documentation

After changing the port stop and restart eXist-db by unloading and loading the LaunchDaemon.


## Install and configure the Jetty Application Server

## Installing Digilib

## Installing Edirom-Online

## Configuring Apache 2

