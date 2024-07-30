# Welcome to the cousins-matter wiki!
On these pages, you'll find all the documentation related to the application.

## Easiest way to run Cousins Matter: Docker

### Easiest of the easiest on Linux or MacOS: use a predefined install script
* Download the script and make it executable:
   ```shell
   $ curl https://raw.githubusercontent.com/leolivier/cousins-matter/main/scripts/docker-start.sh -o docker-start.sh
   $ chmod a+x docker-start.sh
   ```
* Run it the simple way (this will install everything needed in ./cousins-matter):
  ```shell
  $ docker-start.sh -d cousins-matter
  ```
Then, go to http://127.0.0.1:8000/members/profile, login with the superuser account you just created, and complete your profile
**And you're done!**

It will execute in order these steps:
* If needed, create the ./cousins-matter directory. 
* Otherwise, check that the directory does not contain unknown files to prevent any error in the install.
* As normally, there is no .env file in the chosen directory, it will download the .env.example from github and rename it to .env
* Then, it will invite the user to edit ./cousins-matter/.env, and it will exit. 
After editing the .env file according to your needs, you will have to rerun the same command:
  ```shell
  $ docker-start.sh -d cousins-matter
  ```
The script will restart where it stopped and:
* Create the media and data sub directories if needed.
* Pull the image `ghcr.io/leolivier/cousins-matter:latest`.
* Start the image with the proper mounted volumes, the right port and the right command.
* And finally, run the command to create the superuser (which will ask you some questions about this superuser).

You can get a description of the different script options with `docker-start.sh -h`.
Specifically, the '-p port' option allows the application to listen on a port other than the predefined port 8000.

_At the end of the process, it is recommended to move the docker-start.sh script in the cousins-matter directory._

### The manual way
* Create the appropriate directories and cd
    ```shell
    mkdir -p cousins-matter cousins-matter/data cousins-matter/media && cd cousins-matter
    ```
* Setup your .env configuration
  ```
  curl https://raw.githubusercontent.com/leolivier/cousins-matter/main/.env.example -o .env
  ```
  then edit `.env` to set the properties according to your context, see the [Settings](wiki/settings) page.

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
  Copy `.env.example`to `.env` and edit `.env` to set the properties according to your needs, see the [Settings](wiki/settings) page.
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

### Build docker image from the sources
  ```
  docker build -t cousins-matter .
  ```
