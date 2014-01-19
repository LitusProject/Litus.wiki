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
* NPM with LESS ('sudo npm install -g less' will do the trick on ubuntu to install LESS, after npm is installed)

We also require a few PHP extensions (install these either using your package manager, or if not available, through PECL or PEAR).

* INTL
* MailParse
* MCrypt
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

The user Apache user needs write permissions on the following directories. This can be done via either ACLs or just by chowning the directory to that user.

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
bin/Doctrine/doctrine-module orm:schema-tool:create
```

or

```bash
bin/Doctrine/doctrine-module orm:schema-tool:update --force
```

# Step 5: Install Bundles

Before you can install a bundle you need to add the English language.

```sql
INSERT INTO general.languages VALUES(1, 'en', 'English');
ALTER SEQUENCE general.languages_id_seq RESTART WITH 2;
```

The structure of your database will be created by Doctrine, but Doctrine doesn't have default values. To install these go to the following URL.

    http://litus/admin/install/all