# Sahana Installation for Development

For Sahana **development**, even just small tweaks, you should install a Sahana instance on your **local computer**.

Get an overview of...
  - [[What you need|Developer Setup#what-you-need]]

Read how to install it on...
  - [[OpenSuSE Linux|Developer Setup#opensuse]]

Good luck!...and don't forget to share your modifications on **GitHub** (especially if you want/need support from other Sahana developers) - read [here](http://eden.sahanafoundation.org/wiki/DeveloperGuidelines/Git) how to do that.

## What you need

If you want to start developing Sahana, then you need the following:

  - Programming Editor
  - Web Browser
  - Python-2.7 interpreter
  - Python-2.7 libraries:
    - python-lxml
    - python-dateutil
    - python-xlrd
    - python-xlwt
    - python-reportlab
    - python-Shapely 
    - python-geos
    - python-pyparsing
    - python-requests
  - Git
  - web2py and PyDAL (from GitHub)
  - Sahana Eden (from GitHub)

Additional tools or libraries may be needed depending on what exactly you're going to work on, but the above should be good enough to get started.

## OpenSuSE

Since this is my favourite distro for the Linux desktop, here's how you can install a local Sahana instance on OpenSuSE. I have tested this with Leap-42.1, but it should also work with other releases.

Make sure you have _bash_ and _zypper_ installed.

Login under your normal account, and then:

  1. Install a programming editor and a web browser, for instance FireFox and Kate:

     ```
     sudo zypper install kate MozillaFirefox
     ```

  2. Install the Python-2.7 interpreter and libraries:

     ```
     sudo zypper install python python-lxml python-dateutil python-xlrd python-xlwt python-reportlab python-Shapely python-geos python-tweepy python-pyparsing python-requests
     ```

  3. Install some tools:

     ```
     sudo zypper install wget sed git
     ```

  4. Download and execute my setup script:

     ```
     cd
     wget https://raw.githubusercontent.com/nursix/sahana-setup/master/dev/opensuse/sahana-dev-setup.sh
     chmod +x sahana-dev-setup.sh
     ./sahana-dev-setup.sh
     ```

  5. Start Sahana:

     ```
     cd sahana
     ./run
     ```

  7. Open your web browser, and navigate to ```http://localhost:8000/eden```.

If everything worked as expected, you should now see the Sahana default homepage, and be able to login as `admin@example.com` with password `testing`.

You can find the Sahana code in the `~/sahana/eden` directory. 

Hack away!