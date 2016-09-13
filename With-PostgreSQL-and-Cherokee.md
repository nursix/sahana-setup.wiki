# Sahana with PostgreSQL and Cherokee

  - [[Debian|With PostgreSQL and Cherokee#debian]]

## Debian

To install Sahana on a Debian Wheezy or Jessie server with Cherokee+Postgresql:

1. Login as _root_ (or login as a sudo-user and then do `sudo su -` to become _root_)
2. Download the scripts:

  ```
  wget https://raw.githubusercontent.com/nursix/sahana-setup/master/prod/debian/cherokee-postgis-install.sh
  wget https://raw.githubusercontent.com/nursix/sahana-setup/master/prod/debian/cherokee-postgis-configure.sh
  ```
3. Execute the install-script:

  ```
  ./cherokee-postgis-install.sh
  ```
4. Execute the configure-script:

  ```
  ./cherokee-postgis-configure.sh
  ```
