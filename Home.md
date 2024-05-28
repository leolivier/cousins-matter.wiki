# Welcome to the cousins-matter wiki!
You will find the documentation about the application below

* [Easiest way to run Cousins Matter: Docker](#easiest-way-to-run-cousins-matter-docker)
  * [The first time only](#the-first-time-only)
* [Install from the sources](#install-from-the-sources)
* [Run it from sources](#run-it-from-sources)
  * [IMPORTANT](#important)
* [Settings](#settings)
  * [Security](#security)
  * [General Customization](#general-customization)
  * [Log levels](#log-levels)
  * [Network setup](#network-setup)
  * [Internationalization](#internationalization)
  * [Email properties](#email-properties)
* [Upgrade](#upgrade)
  * [Docker](#docker)
  * [From source](#from-source)
* [Other possible actions](#other-possible-actions)
  * [Translate to a new language](#translate-to-a-new-language)
  * [Complete reset of the database](#complete-reset-of-the-database)
  * [Build docker image from the sources](#build-docker-image-from-the-sources)

## Easiest way to run Cousins Matter: Docker

* Create the appropriate directories and cd
    ```
    mkdir -p cousins-matter cousins-matter/data cousins-matter/media && cd cousins-matter
    ```
* Setup your .env configuration
  ```
  curl https://raw.githubusercontent.com/leolivier/cousins-matter/main/.env.example -o .env
  ```
  then edit `.env` to set the properties according to your context, see [Settings](#settings) below.

* Run the docker image
  ```
  docker run --name cousins-matter -p 8000:8000 -d -v ./data:/app/data -v ./.env:/app/.env -v ./media:/app/media ghcr.io/leolivier/cousins-matter
  ```
  Notes:
  1. If you are running on an arm64 platform, don't forget to add the platform option (`--platform linux/arm64`)
  2. Mounted volumes are as follows:
  * `/app/data` must be mounted on a directory where the database will be stored
  * `/app/.env` must be mounted on a file where the environment variables will be stored
  * `/app/media` must be mounted on a directory where the media files will be stored
     
### The first time only
  * Create a superuser:
  ```
  docker exec -it cousins-matter python manage.py createsuperuser
  ```
  and answer the questions, then
  * Go to http://127.0.0.1:8000/members/profile
  * Login with the superuser account you just created
  * Complete your profile
  * **You're good to go!**

## Install from the sources
* Clone the git repo:
  ```
  git clone https://github.com/mariocesar/cousins-matter.git
  ```
* Then cd to the created directory:
   ```
   cd cousins-matter
  ```	
* Install dependencies:
  ```
  pip install -r requirements.txt
  ```

  > __It's better to do that in a pip env or a conda specific environment__

* Update your settings:
  Copy `.env.example`to `.env` and edit `.env` to set the properties according to your needs, see [Settings](#settings) below.
* Create your database
  ```
  python manage.py migrate
  ```
* To have the chat working, you'll need to install redis open source (see [install redis](https://redis.io/docs/latest/operate/oss_and_stack/install/install-redis/)) then start it with the default configuration (just run `redis-server`)

## Run it from sources
* In test/devt mode: 
  ```
  python manage.py runserver
  ```
* In production mode:
  ```
  daphne -b 0.0.0.0 -p 8000 cousinsmatter.asgi:application
  ```
* Then, **only the 1rst time**:
  * Create a superuser:
  ```
  python manage.py createsuperuser
  ```
  and answer the questions, then
  * Go to http://127.0.0.1:8000/members/profile
  * Login with the superuser account you just created
  * Complete your profile
  * You're good to go!
### IMPORTANT
For real production use and a good management of static and media files, you will need to put a reverse proxy in front of the server. It is generally much simpler to use docker for that as everything is pre-installed in the container (see above).
If you want to run from the sources without Docker, instead of running `daphne`, download [lighttpd](https://www.lighttpd.net/), and run `manual-start.sh`
 from the project directory. __WARNING: At the time of writing this, there is an issue on the socket creation, preventing the solution to work, see issue #53

## Settings
Settings can be managed using an .env file (see below).
Many settings are available to customize the site:

### Security
* SECRET_KEY: A secret key that protects your site. Must be outrageously complex!
* MAX_REGISTRATION_AGE: Maximum validity duration for invitation tokens, default is 2MB

### General Customization
* SITE_NAME: The name of the site, default is 'Cousins Matter!
* SITE_DOMAIN: The domain of the site, e.g. myfamily.com, no default.
* BIRTHDAY_DAYS: Number of days in the future to display birthdays, default is 50
* HOME_TITLE: The title of your home page.
* HOME_CONTENT_UNSIGNED: The content of the home page displayed to unsigned users. Can contain html tags, but only one line.
* HOME_CONTENT_SIGNED: The content of the home displayed to users who have signed in. Can contain html tags, but only one line.
* HOME_LOGO: Home page logo, the image file must be located in the media/public folder e.g. '/media/public/cousinsmatter.jpg'.
* SITE_COPYRIGHT: Your site copyright, e.g. 'Copyright © 2024 Cousins Matter'.
* PDF_SIZE: PDF page size for the printed directory. 'A4' or 'letter' size
* DEFAULT_GALLERY_PAGE_SIZE: number of photos per gallery page (changeable on screen), default is 25
* MAX_PHOTO_FILE_SIZE: Max size of each photo, default is 5MB
* MAX_GALLERY_BULK_UPLOAD_SIZE: Maximum size of galleries zip bulk upload file, default is 20MB
* MAX_CSV_FILE_SIZE: Maximum size of CSV import file, default is 2MB
* MESSAGE_MAX_SIZE: Forum message field size (take into account that it could contain one photo), default is 1MB
* MESSAGE_COMMENTS_MAX_SIZE: Comments field size, default is 1000

### Log levels
* DJANGO_LOG_LEVEL: Log level for django and internal libraries, default is DEBUG
* CM_LOG_LEVEL: Log level for cousins matter, default is DEBUG

### Network setup
* ALLOWED_HOSTS: Comma separated list of hosts. The default is '127.0.0.1, localhost'. You MUST set ALLOWED_HOSTS for production!

### Internationalization
* LANGUAGE_CODE: E.g. 'fr' or 'fr-CA'. Default is 'en-US'.
* TIME_ZONE: Time zone, default is 'Europe/Paris'.

### Email properties
EMAIL_HOST: SMTP hostname, no default
EMAIL_PORT: Port to connect to on SMTP server
EMAIL_USE_TLS: SMTP server uses STARTLS if true, default is true
EMAIL_USE_SSL: SMTP server uses SSL if true, default is false
EMAIL_HOST_USER: Username to connect to the SMTP server.
EMAIL_HOST_PASSWORD: Password to connect to the SMTP server
DEFAULT_FROM_EMAIL: Default email address to use when sending email

## Upgrade
### Docker
Pull the latest image and restart the container
```
docker pull leolivier/cousins-matter
docker restart cousins-matter
```

### From source
Refresh sources from github, reinstall packages, migrate the database
```
git pull
pip install -r requirements.txt
python manage.py migrate
```
then restart the daemon

## Other possible actions
### Translate to a new language
```
python manage.py makemessages -l <language_code>
```
then edit the different django.po files in the locale folders and finish with:
```
python manage.py compilemessages
```
which will compile the translations

### Complete reset of the database
Run `./clean_database.sh`
> __WARNING!__ To be used only in dev mode, this totally flushes the local database!
> __WARNING!__ don't use this with a Docker install!

# Build docker image from the sources
  ```
  docker build -t cousins-matter .
  ```
