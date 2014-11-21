# Prerequisites

This guide assumes that you have installed ["Edirom-Online as a service"](Getting-Edirom-Online) and prepared your content following the steps to get the example export data structure in ["Preparing your content for Edirom-Online"](Preparing-your-content-for-Edirom-Online).

In this guide we use the eXist-db built-in tools to copy, configure and access edition data.

# Importing your edition data to eXist-db

* Open eXist-db's dashboard in your browser and authenticate as admin: _http://[localhost_or_IP]:8080_
* Open _Collections_ to get access to the database contents.
* You should see three directories: _apps_, _contents_ and _system_. If there is no _contents_ directory, create it (third button in the toolbar).
* Go to _contents_ by double-clicking on it.
* Click on _Upload resources_ (last button in the toolbar) and then on _Upload_. Find your exported edition data and go to the there contained _contents_ directory. Choose your _edition-MyEdition.xml_ to be uploaded and do this again for the _sources_ and _works_ directories.


