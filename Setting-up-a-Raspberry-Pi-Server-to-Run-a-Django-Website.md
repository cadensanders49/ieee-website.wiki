# Django Website on a Raspberry Pi Server

## Supplies

* Raspberry Pi with: power cable, monitor, SD card for the operating system, and a USB keyboard.
* Access to your router settings
* Wifi
* Some persistence

## Software

* [Python 2](https://www.python.org/downloads/release/python-2713/)
* [MySQL](https://dev.mysql.com)
* [Pip](https://pypi.python.org/pypi/pip)
* [Django](https://www.djangoproject.com)
* [Raspbian Stretch Lite](https://www.raspberrypi.org/downloads/raspbian/)
* [Apache 2](https://httpd.apache.org/download.cgi/)


## Installation

Here is a nice [guide](https://pchelp.ricmedia.com/setup-lamp-server-raspberry-pi-3-complete-diy-guide/) to help you get the server set up. Stop on the WordPress installation page. WordPress will not be needed for this guide.

[Here](https://docs.djangoproject.com/en/1.11/intro/) is a nice guide to get you started with Django. [Here](https://developer.mozilla.org/en-US/docs/Learn/Server-side) is another one.

To broadcast your website for free, use [no-ip.com](https://www.noip.com). Make an account with them, use their free services to create a dynamic ip address for your raspberry pi. The tutorials on the website will guide you through setting up **Port Forwarding**. 

Once this is set up, the server can be run on your forwarded port. For example, if you were able to set up port forwarding with no-ip on your port 8000 your runserver command would look like this.

```
python manage.py runserver 0.0.0.0:<your_port>
```

## Success!

Now you can visit your no-ip address to access your server.