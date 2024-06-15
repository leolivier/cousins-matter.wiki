The settings of Cousins Matter can be managed using an `.env` file in the main directory of the application.

If you are working from the sources, copy the `.env.example` file to `.env` otherwise download it from github like this:
```shell
curl https://raw.githubusercontent.com/leolivier/cousins-matter/main/.env.example -o .env
```
then edit `.env` to set the properties according to your context.

Many settings are available to customize the site:

## Security
* SECRET_KEY: A secret key that protects your site. Must be outrageously complex and kept secret!
* MAX_REGISTRATION_AGE: Maximum validity duration in seconds for invitation tokens, default is 2 days (2*24*3600)

## General Customization
* SITE_NAME: The name of the site, default is 'Cousins Matter!'.
* SITE_DOMAIN: The domain of the site, e.g. myfamily.com, no default.
* SITE_FOOTER: The optional footer of the site, e.g. "the social network of the Simpsons family"
* BIRTHDAY_DAYS: Number of days in the future to display birthdays, default is 50
* HOME_TITLE: The title of your home page.
* HOME_CONTENT_UNSIGNED: The content of the home page displayed to unsigned users. Can contain html tags, but only one line.
* HOME_CONTENT_SIGNED: The content of the home displayed to users who have signed in. Can contain html tags, but only one line.
* HOME_LOGO: Home page logo, the image file must be located in the media/public folder e.g. '/media/public/cousinsmatter.jpg'.
* SITE_COPYRIGHT: Your site copyright, e.g. 'Copyright © 2024 Cousins Matter'.
* SITE_FOOTER: Your site footer, e.g. "the social network of the Simpsons family"
* PDF_SIZE: PDF page size for the printed directory. 'A4' or 'letter' size
* DEFAULT_GALLERY_PAGE_SIZE: number of photos per gallery page (changeable on screen), default is 25
* MAX_PHOTO_FILE_SIZE: Max size of each photo, default is 5MB
* MAX_GALLERY_BULK_UPLOAD_SIZE: Maximum size of galleries zip bulk upload file, default is 20MB
* MAX_CSV_FILE_SIZE: Maximum size of CSV import file, default is 2MB
* MESSAGE_MAX_SIZE: Forum message field size (take into account that it could contain one photo), default is 1MB
* MESSAGE_COMMENTS_MAX_SIZE: Comments field size, default is 1000

## Log levels
* DJANGO_LOG_LEVEL: Log level for django and internal libraries, default is DEBUG
* CM_LOG_LEVEL: Log level for cousins matter, default is DEBUG

## Network setup
* ALLOWED_HOSTS: Comma separated list of hosts. The default is '127.0.0.1, localhost'. You MUST set ALLOWED_HOSTS for production!

## Internationalization
* LANGUAGE_CODE: E.g. 'fr' or 'fr-CA'. Default is 'en-US'.
* TIME_ZONE: Time zone, default is 'Europe/Paris'.

## Email properties
EMAIL_HOST: SMTP hostname, no default
EMAIL_PORT: Port to connect to on SMTP server
EMAIL_USE_TLS: SMTP server uses STARTLS if true, default is true
EMAIL_USE_SSL: SMTP server uses SSL if true, default is false
EMAIL_HOST_USER: Username to connect to the SMTP server.
EMAIL_HOST_PASSWORD: Password to connect to the SMTP server
DEFAULT_FROM_EMAIL: Default email address to use when sending email
