You have two different options. Installing Edirom-Online as a web service on your server/computer or using it as desktop application which will be provided for download in the future.

## Edirom-Online as a service

To run Edirom-Online as a service you have to install the following components: 

* Jetty Application Server (<http://www.eclipse.org/jetty/>), in the newest version (tested with version 9.2.3)
* eXist-db (<http://www.exist-db.org>), in the newest version (tested with version 2.2)
* Digilib (<http://digilib.sourceforge.net/>), in the newest version (tested with version 2.2)
* Apache with mod_proxy (<http://httpd.apache.org/docs/current/mod/mod_proxy.html>)

Install eXist-db and Digilib on different ports. We use Jetty as application server for Digilib, others should work, too. You will find step-by-step guides for different platforms in the following sections.

### Installing components

* Linux
* [Mac OS X](Installing-components-on-OS-X)
* Windows

### Installing Edirom-Online

#### Prerequisites

Edirom Online depends heavily on the javascript framework [ExtJS](http://www.sencha.com/products/extjs/) by Sencha which is included in parts in our code base. We use ExtJS 4.2.1 in the GPL version. To configure and customize Edirom-Online you will need [Sencha Cmd](http://www.sencha.com/products/sencha-cmd/). Please download and install Version 4.0.4.84 from [this site](http://www.sencha.com/products/sencha-cmd/download/) at "Related Links". For further information see [Sencha Cmd documentation](http://docs.sencha.com/cmd/5.x/intro_to_cmd.html).

We assume, that you have Secha Cmd installed in your home directory at ~/bin and that you have edited your PATH environmental variable as follows:

* Edit or create _.profile_: `nano ~/.profile` on macOS Sierra `nano ~/.bash_profile` respectively

* Insert the line: `export PATH=~/[YourUser]/bin/Sencha/Cmd/4.0.4.84:$PATH`

#### Download, configure, build and install Edirom-Online

* Optional: Fork Edirom-Online for your project and download or check out the code from there (see next step).

* Download or check out [Edirom-Online](https://github.com/Edirom/Edirom-Online.git) to a local directory of your choice.

* [Prepare your edition content for Edirom-Online using Edirom-Editor](Preparing-your-content-for-Edirom-Online).

* [Copy your edition content (MEI, TEI and image files)](Getting-your-content-into-Edirom-Online) to the appropriate locations.

##### Configure

* Go to `[PathToYourEdirom-OnlineDirectory]/app/Application.js` and edit l. 61 and 62 to point to your edition's content in eXist-db:

```XML
activeEdition: 'xmldb:exist:///db/contents/[PathToYourEdition.xml]',
activeWork: 'edirom_work_[WorkID]',
```
___

Following our [instructions](Getting-your-content-into-Edirom-Online) this should be equal to:

```XML
activeEdition: 'xmldb:exist:///db/contents/edition-MyEdition.xml',
activeWork: 'edirom_work_[WorkID]',
```
___

* Go to `[PathToYourEdirom-OnlineDirectory]/app/view/window/image/ImageViewer.js` and change l. 45 to:

```JavaScript
imgPrefix: 'http://[IP_or_DomainOfJettyDigilib]:[Port]/digilib/Scaler/'
```

* Go to `[PathToYourEdirom-OnlineDirectory]/add/data/xql/edirom_printPreview.xql` and change l. 18 to:
        
```XQuery
declare variable $facsBasePath := 'http://[IP_or_DomainOfJettyDigilib]:[Port]/digilib/Scaler/';
```

* Go to `[PathToYourEdirom-OnlineDirectory]/add/data/xql/getAnnotation.xql` and change l. 43 to:

```XQuery
declare variable $imageBasePath := 'http://[IP_or_DomainOfJettyDigilib]:[Port]/digilib/Scaler/';
```

* Go to `[PathToYourEdirom-OnlineDirectory]/add/data/xql/getAnnotationPreviews.xql` and change l. 45 to:

```XQuery
declare variable $imageBasePath := 'http://[IP_or_DomainOfJettyDigilib]:[Port]/digilib/Scaler/';
```

* Go to `[PathToYourEdirom-OnlineDirectory]/add/data/xql/getSummary.xql` and change l. 442 and l. 444 to:

```XQuery
then(local:getSourceSummary($doc, 'http://[IP_or_DomainOfJettyDigilib]:[Port]/digilib/Scaler/'))
[…]
then(local:getTextSummary($doc, 'http://[IP_or_DomainOfJettyDigilib]:[Port]/digilib/Scaler/'))
```

* Go to `[PathToYourEdirom-OnlineDirectory]/add/data/xslt/edirom_params.xsl` and change l. 20 to:
```XSLT
<xsl:param name="facsBasePath">http://[IP_or_DomainOfJettyDigilib]:[Port]/digilib/Scaler/</xsl:param>
```

* Go to `[PathToYourEdirom-OnlineDirectory]/add/data/xslt/teiBody2HTML.xsl` and change l. 34 to:
```XSLT
<xsl:param name="graphicsPrefix">http://[IP_or_DomainOfJettyDigilib]:[Port]/digilib/Scaler/</xsl:param>
```

* Go to `[PathToYourEdirom-OnlineDirectory]/add/data/xslt/meiP2html.xsl` and change l. 108 to:
```XSLT
<xsl:param name="graphicsPrefix">http://[IP_or_DomainOfJettyDigilib]:[Port]/digilib/Scaler/</xsl:param>
```

##### Build
		
* Go to `[PathToYourEdirom-OnlineDirectory]/` and build Edirom-Online by typing: `./build.sh`

* After building you will find your Edirom-Online application package in `[PathToYourEdirom-OnlineDirectory]/build-xar/Edirom-Online-0.1-[DateAndTimeOfBuild].xar`

##### Install

* Open your eXist-db dashboard at _http://[IP_or_DomainOfeXist-db]:8080_, authenticate as admin and open the _Package Manager_.

* Install your Edirom-Online by clicking on the blue "+"-button in the upper left corner of _Package Manager_ and upload your Edirom-Online xar file.

* When the upload has finished close _Package Manager_. You will find a new application icon _"Edirom Online"_ in your eXist-db dashboard. By clicking on it your Edirom-Online should start in a new browser window or tab.