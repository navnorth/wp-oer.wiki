## General
This allows you to update the general settings of OER. There are two sections here: PDF Embeds and Screenshot Utility.

### PDF Embeds
For the PDF settings, this will allow you to update the default viewer you would want for PDFs.

#### Local PDF Resources
PDFs uploaded locally can be viewed via Mozilla Viewer or Google Viewer or it can be downloaded only. 

#### External PDF Resources
PDFs that have external URLs can be viewed via Mozilla Viewer or Google Viewer or it can be downloaded only.

### Screenshot Utility
You have the option to update the settings of using the screenshot.

#### Disable Screenshots
OER plugin will not take any screenshot when creating a new resource.

#### Enable server-side screenshots
Automatically takes screenshot on every new resource created. So there’s no need to add featured image manually. Our only option here is to use xvfb.

> ##### Use xvfb
> Typically necessary on Linux installations. This allows to take screenshots in the background heedlessly without showing actual > > processing.

> > ##### Python Executable
> > This is the path of where Python is installed on the server. Since this vary depending on the Linux version used, the path needs to be specified here(ie. /usr/local/bin/python)

> > ##### Python screenshot script
> > This is the path of the screenshot script that is built using Python. We have a python script included in the OER plugin files. It can be found in /bin/screenshot.py.

#### Use an external screenshot service
If this is chosen, it will take a screenshot on newly created resource by using the service URL provided. The format of the url depends on the service the client subscribed into. Example, if they subscribe to site-shot.com, the format of the service url should be https://api.site-shot.com/?url=$url&userkey=HQKRAKBKRARAAJBKYEIAAQ. These external screenshot services are not usually free so you need to subscribe and generate an API Key before it can be used.

## Styles
This setting allows you to make adjustments to the look and feel of the OER pages. For more fine-tuned customizations, additional CSS can be provided to be included on all OER pages.

## Meta Data Fields
This settings allows you to update the placeholder text of the Meta Data fields.