# Prerequisites

This guide assumes that you have installed ["Edirom-Online as a service"](Getting-Edirom-Online) and prepared your content following the steps to get the example export data structure in ["Preparing your content for Edirom-Online"](Preparing-your-content-for-Edirom-Online).

# Importing your edition's data to eXist-db

* Open eXist-db's dashboard in your browser and authenticate as admin: _http://[localhost_or_IP]:8080_
* Open _Collections_ to get access to the database contents.
* You should see three directories: _apps_, _contents_ and _system_. If there is no _contents_ directory, create it (third button in the toolbar).
* Go to _contents_ by double-clicking on it.
* Click on _Upload resources_ (last button in the toolbar) and then on _Upload_. Find your exported edition data and go to the there contained _contents_ directory. Choose your _edition-MyEdition.xml_ to be uploaded and do this again for the _sources_ and _works_ directories.

# Importing your edition's image files to Digilib

Copy the exported image files to Digilib: `sudo cp -R [PathToYourExportedData]/images/edition-MyEdition [PathToYourDigilib]/webapps/contents/images-100/`.

You are now prepared to see your edition in Edirom-Online following [these steps](Getting-Edirom-Online#download-build-and-install-edirom-online).

## Optional: Advanced image handling

If you have followed the instructions for ["Edirom-Online as a service"](Getting-Edirom-Online#edirom-online-as-a-service) you will also have directories named _images-50_ and _images-25_ in your Digilib's _contents_ directory. Here you can store already-resized images (50% and 25%) of your source images, which then will be respectively selected by Digilib for loading when zoom levels are changed (e.g. in the source view of Edirom-Online). This function mainly accelerates image loading processes.

If you want to use this function resize the exported images with your preferred image processing application preserving (!) the directory structure and file names. Copy these two new image sets to _images-50_ and _images-25_ the same way as described above. Digilib respectively Edirom-Online will then be able to find the needed images on its own. If you want further information on this please see Digilib's documentation on ["Directory layout for images"](http://digilib.sourceforge.net/image-directories.html).

