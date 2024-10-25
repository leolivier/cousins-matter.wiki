The settings of Cousins Matter can be managed using an `.env` file in the main directory of the application.

If you used the docker-install.sh script to install cousins-matter as described in [Install: the easiest way using Docker](https://github.com/leolivier/cousins-matter/wiki#the-easiest-way-to-run-cousins-matter-docker) , an example .env file has been downloaded for you automatically and the SECRET_KEY has been generated automatically (**don't overwrite it!**).

If you are working from the sources, copy the `.env.example` file to `.env` 

In both cases, you now need to edit `.env` to set the properties according to your context as described below.

Many settings are available to customize the site:

## Security
* `SECRET_KEY`: A secret key that protects your site. Must be outrageously complex and kept secret!

  _(Again, if you used docker-install.sh, it was already generated for you, don't overwrite it.)_
* `MAX_REGISTRATION_AGE`: Maximum validity duration in seconds for invitation tokens, default is 2 days (2*24*3600)

## General Customization
### Site
* `SITE_NAME`: The name of the site, default is 'Cousins Matter!'.
* `SITE_DOMAIN`: The domain of the site, e.g. myfamily.com, no default.
* `SITE_FOOTER`: The optional footer of the site, e.g. "the social network of the Simpsons family"
* `SITE_LOGO`: The optional relative URL of your site logo (in the upper left corner). Must have a 4:1 ratio. **MUST BE STORED IN** the media/public folder of your site and thus, **the URL must start with '/media/public'** (e.g. SITE_LOGO='/media/public/my-own-logo.jpg')
* `SITE_COPYRIGHT`: Your site copyright, e.g. 'Copyright © 2024 Cousins Matter'.
* `SITE_FOOTER`: Your site footer, e.g. "the social network of the Simpsons family"
### Members
* `ALLOW_MEMBERS_TO_CREATE_MEMBERS`: Default is True. To forbid members to create and manage other members, set to False and only admins will be able to do it
* `ALLOW_MEMBERS_TO_INVITE_MEMBERS`: Default is True. To forbid members to invite other members to join the site, set to False and only admins will be able to do it
* `BIRTHDAY_DAYS`: Number of days in the future to display birthdays, default is 50
* `INCLUDE_BIRTHDAYS_IN_HOMEPAGE`: Should the birthdays be included in the home page for authenticated members? Default is True
* `PDF_SIZE`: PDF page size for the printed directory. 'A4' or 'letter' size. Default is A4.
* `MAX_CSV_FILE_SIZE`: Maximum size of CSV members import file, default is 2MB
### Galleries
* `DEFAULT_GALLERY_PAGE_SIZE`: number of photos per gallery page (changeable on screen), default is 25
* `MAX_PHOTO_FILE_SIZE`: Max size of each photo, default is 5MB
* `MAX_GALLERY_BULK_UPLOAD_SIZE`: Maximum size of galleries zip bulk upload file, default is 20MB
### Messages
* `MESSAGE_MAX_SIZE`: Forum message field size (take into account that it could contain one photo), default is 1MB
* `MESSAGE_COMMENTS_MAX_SIZE`: Comments field size, default is 1000

## Log levels
* `DJANGO_LOG_LEVEL`: Log level for django and internal libraries, default is INFO
* `CM_LOG_LEVEL`: Log level for cousins matter, default is INFO

## Network setup
* `ALLOWED_HOSTS`: Comma separated list of hosts. The default is '127.0.0.1, localhost'. __You MUST set ALLOWED_HOSTS for production__ and it has to contain your full site url and sometimes, depending on your host network settings, the site general IP eg:

  `ALLOWED_HOSTS=127.0.0.1,localhost,my.cousins-matter.com,165.157.221.171`

* `CORS_ALLOWED_ORIGINS`: Comma separated list of hosts. Default is empty. 

  __WARNING!__
  If your log shows errors like 

  `Forbidden (Origin checking failed - https://my.cousins-matter.com/ does not match any trusted origins.): /members/login/`

  you should set `CORS_ALLOWED_ORIGINS=<your full domain>` (e.g. https://my.cousins-matter.com) in .env, 

  __Don't use the python syntax shown in the  error!__. 

  If you have multiple hosts, provide them separated with commas, e.g.  

  `CORS_ALLOWED_ORIGINS=https://my.cousins-matter.com,https://my.cousins-matter.org`

  For information the `CSRF_TRUSTED8ORIGINS` is set to the value of `CORS_ALLOWED_ORIGINS`

## Internationalization
* `LANGUAGE_CODE`: E.g. 'fr' or 'fr-CA'. Default is 'en-US'.
* `TIME_ZONE`: Time zone, default is 'Europe/Paris'.

## Email properties
* `EMAIL_HOST`: SMTP hostname, no default
* `EMAIL_PORT`: Port to connect to on SMTP server
* `EMAIL_USE_TLS`: SMTP server uses STARTLS if true, default is true
* `EMAIL_USE_SSL`: SMTP server uses SSL if true, default is false
* `EMAIL_HOST_USER`: Username to connect to the SMTP server.
* `EMAIL_HOST_PASSWORD`: Password to connect to the SMTP server
* `DEFAULT_FROM_EMAIL`: Default email address to use when sending email
