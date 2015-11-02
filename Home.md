## Introduction
CEF Python is an open source project founded by Czarek Tomczak in 2012 to provide python bindings for the Chromium Embedded Framework. See the growing list of applications using CEF on wikipedia. Examples of embedding CEF browser are available for many popular GUI toolkits including: wxPython, PyGTK, PyQt, PySide, Kivy, Panda3D and PyWin32.

Some use cases for CEF:

* Embed a web browser control with great HTML5 support (based on Chromium)
* Use it to create a HTML5 based GUI in an application. This can act as a replacement for GUI toolkits like wxWidgets/Qt/Gtk. For native communication between javascript and python use javascript bindings. Another option is to run an internal python web server and use websockets/XMLHttpRequest for js<>python communication. This way you can write a desktop app in the same way you write web apps.
* Render web content off-screen in applications that use custom drawing frameworks. See the Kivy and Panda3D examples.
* Use it for automated testing of existing web applications. Use it for web scraping, or as a web crawler or other kind of internet bots.

## Supported Python versions and platforms
* Supported Python versions: 2.7 (Python 3.4 will be supported soon, see Issue 121)
* Supported platforms: Windows, Linux, Mac (both 32bit and 64bit binaries are available for all platforms)

## Downloads
* For Windows: see the Download_CEF3_Windows wiki page.
* For Linux: see the Download_CEF3_Linux wiki page.
* For Mac: see the Download_CEF3_Mac wiki page.

## Help
* Documentation is on the wiki pages. Start with the API page.
* Ask questions and report problems on the CEF Python Forum.
* Please do not use the Issue Tracker for asking questions.
* Instructions on how to enable Flash Player are on the Plugins wiki page.
* Having problems with playing audio or video? See the AudioVideo wiki page.

## Watch the project
* To watch all issues updates subscribe to the issueupdates RSS feed
* To watch Git commits subscribe to the gitchanges RSS feed
* Starring issue gets you email notifications when issue is updated
* Join the Forum and set membership settings to send Daily summaries via email

## Support development
If you are interested in donating time to help with the CEF Python development please see the InternalDevelopment wiki page. If you would like to support general CEF Python development efforts by making a donation please click the Paypal "Donate" button to the right. At this time CEF Python is unable to accept donations that sponsor the development of specific features. If you are interested in sponsorship opportunities please contact Czarek directly.

## Thanks
* Thanks to the numerous individuals that made a Paypal donation: Walter Purvis, Rokas Stupuras, Alex Rattray, Greg Kacy, Paul Korzhyk.
* Thanks to those that have donated their time through code contributions: see the AUTHORS.txt file. Patches can be attached in the issue tracker.
* Many thanks to Cyan Inc. for sponsoring this project, making CEF Python 3 more mature. Lots of new features were added, including javascript bindings and Linux support.
* Thanks to Rentouch GmbH for sponsoring the development of the off-screen rendering support in CEF Python 3.
* Thanks to Thomas Wusatiuk for sponsoring the development of the web response reading features in CEF Python 3.
* Thanks to Adam Duston for donating a Macbook to aid the development of the Mac port.

## Built a cool app?
Built a cool app using CEF Python and would like to share info with the community? Talk about it on the CEF Python Forum.

## Familiar with PHP or Go?
The author of CEF Python is also working on CEF bindings for other languages such as PHP and Go. For PHP take a look at the PHP Desktop project. For Go see the CEF2go project on GitHub.