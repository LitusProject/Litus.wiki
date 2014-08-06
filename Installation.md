# Why do we need this page?

The reason we need this page is quite simple. This project is more than just php code. It requires more than just access to the php code. The database has to be created, the apache user (www-data on linux) needs permission to read all the code and permission to write to parts of it.
This page tells you what you need to do to install the Litus software, besides simply checking out the code.

# Step 1: Install

The Litus projects requires quite a few programs to be installed.

* Apache 2 (or any other web server with php)
* PHP5 (At least PHP5.4 is required for some features)
* PostgreSQL
* phpPgAdmin (not mandatory, but it's advised to install this if you want to access the database yourself)
* FOP (not mandatory, but needed to generate PDFs)
* NPM with LESS (`sudo npm install -g less` will do the trick on ubuntu to install LESS, after npm is installed)

We also require a few PHP extensions (install these either using your package manager, or if not available, through PECL or PEAR).

* INTL
* MailParse
* Mongo
* OAuth
* Memcached

* Archive_Tar

To install these, please look for tutorials on the internet.

# Step 2: Configuration

Navigate to the _config/_ directory. Here, you will the following configuration files. For each of these, you need to make a copy, omitting the _.dist_ extension.

* database.config.php.dist: The database configuration
* lilo.config.php.dist: Lilo instance configuration

# Step 3: Fix Permissions

The user Apache user needs write permissions on the following directories. This can be done via either ACLs or just by chowning the directory to that user. Note that chowning may cause problems when pulling changes to any of those directories.

    data/banner/images
    data/br/files
    data/cache
    data/calendar/posters
    data/common/profile
    data/cudi/files
    data/hydrators
    data/page/files
    data/proxies
    public/_assetic

It can be easier to use ACLs for development builds, as these still allow you to edit the files yourself.

On linux you can use the `setfacl` utility provided by the `acl` package. Make sure your FS supports ACLs out of the box (e.g. xfs) or that the filesystem is mounted with the appropriate options (add `acl` to the options in `/etc/fstab` for ext{2,3,4}).
```bash
setfacl -mu:www-data:rwx -md:u:www-data:rwx \
    data/banner/images \
    data/br/files \
    data/cache \
    data/calendar/posters \
    data/common/profile \
    data/cudi/files \
    data/hydrators \
    data/page/files \
    data/proxies \
    public/_assetic
```

On OS X, "simply" run
```bash
chmod -R +a "_www allow read,write,execute,delete,append,readattr,writeattr,readextattr,writeextattr,readsecurity,list,search,add_file,add_subdirectory,delete_child,directory_inherit,file_inherit" \
    data/banner/images \
    data/br/files \
    data/cache \
    data/calendar/posters \
    data/common/profile \
    data/cudi/files \
    data/hydrators \
    data/page/files \
    data/proxies \
    public/_assetic
```

# Step 4: Initialize Database

```sql
CREATE SCHEMA acl AUTHORIZATION litus;
CREATE SCHEMA api AUTHORIZATION litus;
CREATE SCHEMA br AUTHORIZATION litus;
CREATE SCHEMA cudi AUTHORIZATION litus;
CREATE SCHEMA forms AUTHORIZATION litus;
CREATE SCHEMA gallery AUTHORIZATION litus;
CREATE SCHEMA general AUTHORIZATION litus;
CREATE SCHEMA logistics AUTHORIZATION litus;
CREATE SCHEMA mail AUTHORIZATION litus;
CREATE SCHEMA nodes AUTHORIZATION litus;
CREATE SCHEMA publications AUTHORIZATION litus;
CREATE SCHEMA quiz AUTHORIZATION litus;
CREATE SCHEMA shifts AUTHORIZATION litus;
CREATE SCHEMA sport AUTHORIZATION litus;
CREATE SCHEMA syllabus AUTHORIZATION litus;
CREATE SCHEMA tickets AUTHORIZATION litus;
CREATE SCHEMA users AUTHORIZATION litus;
```

Use the following command to create the structure of the database in PostgreSQL.

```bash
bin/litus.sh orm:schema-tool:create
```

or

```bash
bin/litus.sh orm:schema-tool:update --force
```

# Step 5: Install Bundles

The structure of your database will be created by Doctrine, but Doctrine doesn't have default values. To install these, execute the following command.

```bash
bin/litus.sh install:all
```

# Future: updating

In the future you will have to update the database schema regularly.
While you can simply run
```bash
bin/litus.sh orm:schema-tool:update --force
```
this will only work for some changes. Other changes (renaming of a
column, adding a column &hellip;) cannot automatically be performed
by Doctrine.  
That's why you should always use
```bash
bin/update.sh
```
to update your database schema to the latest version. This script
also runs `install:all` again to make sure everything is configured
properly. It also rebuilds all assets used by Assetic.