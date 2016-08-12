# Sahana Installation for Development

For Sahana **development**, even just small tweaks, you should install a Sahana instance on your **local computer**.

Get an overview of...
  - [[What you need|Developer Setup#what-you-need]]

Read how to install it on...
  - [[OpenSuSE Linux|Developer Setup#opensuse]]

Good luck!...and don't forget to share your modifications on **GitHub** (especially if you want/need support from other Sahana developers) - read [here](http://eden.sahanafoundation.org/wiki/DeveloperGuidelines/Git) how to do that.

## What you need

Here is a checklist what you need to start developing Sahana:

  1. If you want to be able to publish your modifications on GitHub, then you should get a **GitHub account at http://github.com**, and then **fork Sahana at https://github.com/sahana/eden**

  2. Install these software packages on your local computer:
     - a **Programming Editor** (of your choice)
     - a modern **Web Browser** (of your choice, e.g. FireFox)
     - **Python-2.7 interpreter**
     - **Python-2.7 libraries**:
       - python-lxml
       - python-dateutil
       - python-xlrd
       - python-xlwt
       - python-reportlab
       - python-Shapely 
       - python-geos
       - python-pyparsing
       - python-requests
     - **Git**

  3. Set up a local Sahana instance:
     - **web2py and PyDAL** (from GitHub)
     - **Sahana Eden** (from your GitHub fork)

## OpenSuSE

Since this is my favourite distro for the Linux desktop, here's how you can install a local Sahana instance on OpenSuSE. I have tested this with Leap-42.1, but it should also work with other releases.

Make sure you have _bash_ and _zypper_ installed.

Login under your normal account, and then:

  1. If you want to be able to publish your modifications on GitHub, then you should get a **GitHub account at http://github.com**, and then **fork Sahana at https://github.com/sahana/eden**

  2. Install a programming editor and a web browser, for instance FireFox and Kate:

     ```
     sudo zypper install kate MozillaFirefox
     ```

  3. Install the Python-2.7 interpreter and libraries:

     ```
     sudo zypper install python python-lxml python-dateutil python-xlrd python-xlwt python-reportlab python-Shapely python-geos python-tweepy python-pyparsing python-requests
     ```

  4. Install some tools:

     ```
     sudo zypper install wget sed git
     ```

  5. Download my setup script and make it executable:

     ```
     wget https://raw.githubusercontent.com/nursix/sahana-setup/master/dev/opensuse/sahana-dev-setup.sh
     chmod +x sahana-dev-setup.sh
     ```

  6. Run the setup script (replace [username] with your GitHub username, or omit the `git:` URL if you don't have a Sahana fork):

     ```
     ./sahana-dev-setup.sh ~/sahana git://github.com/[username]/eden.git
     ```

  6. Start Sahana:

     ```
     cd sahana
     ./run
     ```

  7. Open your web browser, and navigate to ```http://localhost:8000/eden```.

If everything worked as expected, you should now see the Sahana default homepage, and be able to login as `admin@example.com` with password `testing`.

You can find the Sahana code in the `~/sahana/eden` directory. 

Hack away!