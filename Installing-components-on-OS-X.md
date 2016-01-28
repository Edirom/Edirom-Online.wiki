This step-by-step guide reflects the installation of the needed components on a Mac running **OS X 10.9.5** Mavericks and **OS X 10.10.5** Yosemite.

## Preparing your system

Perform all needed system updates and install Java. Until OS X 10.9 Apple provided its own Java (1.6) implementation as an optional installation aside the newer Java releases by Oracle (1.7/1.8). From OS X 10.10 onwards you are guided to the Oracle Java download pages (https://www.java.com/de/download/). Nevertheless which version of OS X you are using, please make sure to have the most current release of Java installed.

## Install and configure eXist-db

Download the installer. To install eXist-db respectively Edirom-Online on a (probably "headless") Server we take the JAR-file of the current stable release of eXist-db: http://sourceforge.net/projects/exist/files/Stable/.

Create the directory `/Library/eXist` and install eXist-db into it by following the instructions for headless installation in the eXist-db [Documentation](http://exist-db.org/exist/apps/doc/documentation.xml) section [Advanced Installation Methods](http://exist-db.org/exist/apps/doc/advanced-installation.xml#headless). To automatically start eXist-db at system startup it is important to run the command
`sudo /Library/eXist/tools/wrapper/bin/exist.sh install` after installation. This will create and load a LaunchDaemon named `org.eXist-db.wrapper.eXist-db.plist` in `/Library/LaunchDaemons`.

Create a daemon user _eXist_ which will be responsible for running eXist-db. You can do this manually in the _User_ section of _System Preferences_. A more convenient possibility is to use a script provided [here](http://serverfault.com/a/532860) (see instructions there). This will create an appropriate OS X daemon user which won't appear in the list of users shown in the GUI.

You can now tell your system to execute eXist-db as user _eXist_:

* Unload the LaunchDaemon: `sudo launchctl unload -w /Library/LaunchDaemons/org.eXist-db.wrapper.eXist-db.plist`

* Change permissions on /Library/eXist: `sudo chown -R _exist:_exist /Library/eXist`

* Edit the LaunchDaemon (`sudo nano /Library/LaunchDaemons/org.eXist-db.wrapper.eXist-db.plist`) and insert the key _UserName_ and the string "_exist". The complete plist file is shown here:

		<?xml version="1.0" encoding="UTF-8"?>
		<!DOCTYPE plist PUBLIC "-//Apple Computer//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
		<plist version="1.0">
			<dict>
				<key>Label</key>
				<string>org.eXist-db.wrapper.eXist-db</string>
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

* Make sure that _root_ is still the owner of the plist file: `sudo chown root:wheel /Library/LaunchDaemons/org.eXist-db.wrapper.eXist-db.plist`. Otherwise the LaunchDaemon won't load on system boot.

* Load the LaunchDaemon: `sudo launchctl load -w /Library/LaunchDaemons/org.eXist-db.wrapper.eXist-db.plist`.

You can test your configuration by opening _http://[IP_or_DomainOfeXist-db]:8080_ in your browser. You should now see the eXist-db dashboard.

Optional: You can change the port on which eXist-db respectively the underlying Jetty Application Server ist listening. Open `/Library/eXist/tools/jetty/etc/jetty.xml` and change the value of _jetty.port_ to the desired value in line 38:
		
		<Set name="port"><SystemProperty name="jetty.port" default="8080"/></Set>
		
This has to be done when you are installing eXist-db on a machine running **OS X Server (4.x/5.x)** because eXist-db's default ports are needed by the OS X Server App.

See also the section [Troubleshooting – Port Conflicts](http://exist-db.org/exist/apps/doc/troubleshooting.xml#port-conflicts) in the eXist-db Documentation.

After changing the port stop and restart eXist-db by unloading and loading the LaunchDaemon.


## Install and configure the Jetty Application Server

Download your prefered package for the latest stable release from: http://download.eclipse.org/jetty/.

Create the directory `/Library/Jetty` and copy the extracted content of the downloaded package to this directory.

Create the user _jetty_ to run this Jetty instance the same way as in the eXist-db section above.

Change ownership of the directory `/Library/Jetty` to this new user: `sudo chown -R _jetty:_jetty /Library/Jetty`.

To be able to start the Jetty server on system boot, create a new LaunchDaemon plist file: `sudo nano /Library/LaunchDaemons/org.eclipse.jetty.plist`. See the complete plist file here.

		<?xml version="1.0" encoding="UTF-8"?>
		<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
		<plist version="1.0">
			<dict>
        		<key>Label</key>
        		<string>org.eclipse.jetty</string>
        		<key>WorkingDirectory</key>
        		<string>/Library/jetty</string>
        		<key>ProgramArguments</key>
        			<array>
                		<string>/user/bin/java</string>
                		<string>-jar</string>
                		<string>start.jar</string>
        			</array>
        		<key>UserName</key>
        		<string>_jetty</string>
        		<key>RunAtLoad</key>
        		<true/>
        		<key>KeepAlive</key>
        		<false/>
			</dict>
		</plist>

Save the plist file and verify that it is owned by _root_: `sudo chown root:wheel /Library/LaunchDaemons/org.eclipse.jetty.plist`

Because this Jetty server instance will listen to the same port as eXist's build in Jetty Server, we have to change the port here: `sudo nano /Library/jetty/start.d/http.ini`and change the value of _jetty.port_ to _8081_. For more information on this please see [Changing the Jetty Port](http://www.eclipse.org/jetty/documentation/current/quickstart-running-jetty.html#quickstart-changing-jetty-port) in the [Jetty Documentation](http://www.eclipse.org/jetty/documentation/current/).

Now you can load the LauchDaemon to start this Jetty instance: `sudo launchctl load -w /Library/LaunchDaemons/org.eclipse.jetty.plist`. You shold now be able to access the server in your browser on the adress: _http://[localhost_or_IP]:8081_.

## Install and configure Digilib 

Download the latest stable release from: http://sourceforge.net/projects/digilib/files/.

We will install Digilib as a web application provided by the previously installed Jetty Application Server. For further information on installing and configuring Digilib please see the [Digilib Documentation](http://digilib.sourceforge.net/index.html) pages. 

* Stop Jetty: `sudo launchctl unload -w /Library/LaunchDaemons/org.eclipse.jetty.plist`

* Create a directory for the Digilib web application: `sudo mkdir /Library/Jetty/webapps/digilib`

* Copy the downloaded Digilib war file to this directory and extract it: `jar -xf digilib-webapp-2.2.2-srv2.war`

* Delete the war file: `sudo rm /Library/Jetty/webapps/digilib/digilib-webapp-2.2.2-srv2.war`

* Create a directory _contents_ with three subdirectories named _images-100_, _images-50_, _images-25_:

	* `sudo mkdir /Library/Jetty/webapps/digilib/contents`

	* `sudo mkdir /Library/Jetty/webapps/digilib/contents/images-100`

	* `sudo mkdir /Library/Jetty/webapps/digilib/contents/images-50`

	* `sudo mkdir /Library/Jetty/webapps/digilib/contents/images-25`

* Duplicate the configuration file _digilib-config.xml.template_ to _digilib-config.xml_: `sudo cp /Library/Jetty/webapps/digilib/WEB-INF/digilib-config.xml.template /Library/Jetty/webapps/digilib/WEB-INF/digilib-config.xml`

* Edit _digilib-config.xml_ and define the parameter _basedir-list_:
	* `sudo nano /Library/Jetty/webapps/digilib/WEB-INF/digilib-config.xml`
	
	* change line 19 to:
		
			<parameter name="basedir-list" value="/Library/Jetty/webapps/digilib/contents/images-100:/Library/Jetty/webapps/digilib/contents/images-50:/Library/Jetty/webapps/digilib/contents/images-25" />

* Copy an example image file to the directory _images_100_.

* Start Jetty: `sudo launchctl load -w /Library/LaunchDaemons/org.eclipse.jetty.plist`

You can now check your Digilib installation by opening _http://[IP_or_DomainOfJettyDigilib]:8081/digilib/_. You should see a list with files and direcories. You should also be able to open _http://[IP_or_DomainOfJettyDigilib]:8081/digilib/digilib.html_, where you will see Digilib's image viewer interface and your example image file. As a third test it should be possible to directly access your image file in the browser at _http://[IP_or_DomainOfJettyDigilib]:8081/digilib/Scaler/[your_image_file]?mo=file_.

You are now ready to install Edirom-Online proceeding the instructions at [Installing Edirom-Online](Getting-Edirom-Online#installing-edirom-online).