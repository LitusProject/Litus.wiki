# Why do we need this page?

The reason we need this page is quite simple. This project is more than just php code. It requires more than just access to the php code. The database has to be created, the apache user (www-data on linux) needs permission to read all the code and permission to write to parts of it.
This page tells you what you need to do to install the Litus software, besides simply checking out the code.

# Step 1

The Litus projects requires quite a few programs to be installed:

* apache2 (or any other web server with php)
* php5 (php5.4 is required to use all features)
* postgresql
* phppgadmin (not mandatory, but it's advised to install this if you want to access the database yourself)
* fop (not mandatory, but needed to generate .pdfs, which is done in the cudi module, the br module...)
* npm with less