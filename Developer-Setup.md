## What you need

  - [[What you need|Developer Setup#What you need]]
  - [[OpenSuSE Leap 42.1|Developer Setup#OpenSuSE Leap 42.1]]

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

## OpenSuSE Leap-42.1

Since this is my favourite distro for the Linux desktop, here's how you can get up to speed with OpenSuSE Leap-42.1:

Login under your normal account, and make sure you have _bash_ and _zypper_ installed ;) and then:

  1. Install a programming editor and a web browser, for instance FireFox and Kate:

     ```
     sudo zypper install kate MozillaFirefox
     ```

  2. Install Python-2.7 interpreter and libraries:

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
     wget https://raw.githubusercontent.com/nursix/sahana-setup/master/sahana-dev-setup.sh
     chmod +x sahana-dev-setup.sh
     ./sahana-dev-setup.sh
     ```

  5. Run Eden:

     ```
     cd sahana
     ./run
     ```

  7. Open your web browser, and navigate to ```http://localhost:8000/eden```.

If everything worked as expected, you should now see the Sahana default homepage, and be able to login as `admin@example.com` with password `testing`.



