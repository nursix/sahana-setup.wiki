# Sahana with MySQL and Apache

  - [[Debian|With MySQL and Apache#debian]]

## Debian

To install Sahana on a Debian Wheezy or Jessie server with Apache+MySQL:

1. Login as _root_ (or login as a sudo-user and then do `sudo su -` to become _root_)
2. Download the scripts:

  ```
  wget https://raw.githubusercontent.com/nursix/sahana-setup/master/prod/debian/apache-mysql-install.sh
  wget https://raw.githubusercontent.com/nursix/sahana-setup/master/prod/debian/apache-mysql-configure.sh
  ```
3. Execute the install-script:

  ```
  ./apache-mysql-install.sh
  ```
4. Execute the configure-script:

  ```
  ./apache-mysql-configure.sh
  ```
