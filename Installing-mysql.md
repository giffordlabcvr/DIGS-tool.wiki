**Installing MySQL on mac from tar**


# change to root user

su -

# move the unpacked mysql folder to /usr/local/mysql

mv /Users/rob/Downloads/mysql-5.6.15-osx10.6-x86/ /usr/local/mysql

scripts/mysql_install_db --user=mysql

chown -R rob 