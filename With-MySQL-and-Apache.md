# Installing Sahana with MySQL and Apache

  - [[Debian|With MySQL and Apache#debian]]

## Debian

To install Sahana on a Debian Wheezy or Jessie server with Apache+MySQL:

1. Login as _root_ (or login as a sudo-user and then do `sudo su -` to become _root_)
2. Download the scripts:

  ```
  wget https://raw.githubusercontent.com/nursix/sahana-setup/master/install-sahana-apache-mysql.sh
  wget https://raw.githubusercontent.com/nursix/sahana-setup/master/configure-sahana-apache-mysql.sh
  ```
3. Execute the install-script:

  ```
  ./install-sahana-apache-mysql.sh
  ```
4. Execute the configure-script:

  ```
  ./configure-sahana-apache-mysql.sh
  ```
