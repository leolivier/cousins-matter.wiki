# Customization of your site

## Settings
See [Settings](settings) for the customization through changing settings

## Creating pages
Admin can create or update static pages using the "Edit Page" feature in the navigation bar. Only admins can access this feature!
When creating a page, a form opens and you have to fill a few fields.
* URL: this field will be used afterwards to show the page. ALL URLs MUST START WITH /pages/.
  Then, there are different categories:
  * "About" pages including privacy policy described below must start with /pages/\<language-code\>/about/\<page-slug\>. They are displayed on the right side of the nav bar under a question mark sign.
  * "Home" pages are pages that starts with '/pages/\<language-code\>/home/. See [Home Page](#home-page) below
  * "Static" pages are pages that starts with '/pages/publish/'. They can have 2 subforms: 
    * /pages/publish/\<page-slug\>: the title of these pages is shown directly in the navbar
    * /pages/publish/\<menu-name\>/\<page-slug\>: These are dropdown menu the name of which is "menu-name" (shown in the navbar) and the title of each page is shown in the dropdown list
  * Message pages, with an URL starting with '/pages/message/', see [Showing an admin message on all pages](#showing-an-admin-message-on-all-pages)
  * Any other URL, as long as it starts with /pages/ can be included in other pages as a link but won't be accessible through the menu bar.
* Title: this is the string which is shown in the menus
* Content: this is the content of the page. It can be edited with the rich editor
* A check box named "Authorize comments" is shown but not used at the moment

**IMPORTANT**: At the moment, the only way to remove a page is to use the django admin view (\<your site url\>/admin)

## Privacy management
Static pages (one per language) describing the privacy policy of the site are loaded in the database at the first application startup.
These pages can be customized through the standard "Edit Page" feature described above.

**WARNING**: Don't change the URL of this page! The pattern if this URL is /pages/\<language-code\>/about/privacy-policy . If you modify this pattern, the privacy policies won't be accessible anymore!

## Custom footer
See [General Customization](settings#general-customization) in [Settings](settings)

## Home Page
Your site needs two different home pages: 
* The first one for non authenticated people where you can explain the purpose of your site without giving too much details and nothing private.
* The second one is the page for your members once they are logged in.
You can edit those 2 pages directly from the default home page or from the page list.

**CAUTION**: Don't change the URLs of these pages otherwise it won't work!!!

## Showing an admin message on all pages
Administrators can create special pages with an URL starting with '/pages/message/'. The title of this page is used only in the page list of the "edit pages" menu. The content of these pages is shown as a notification at the top of each page and can be closed but will reappear on ech new page as long as the page exists in the database.
You can create either on page with URL '/pages/message/' or any number of pages all starting with with '/pages/message/' and each page will be shown as a specific notification.

## Themes
To create your own theme, you must apply new values to Bulma variables in the file named media/public/theme.css (this file is mounted in the docker images if you use Docker).
The customization must have the following format:
```css
:root {
  --bulma-xxx: value;
  --bulma-yyy: value;
  --bulma-zzz: value;
}
```

e.g.

```css
:root {
  --bulma-body-font-size: 16px;
  --bulma-primary-h: 155deg !important;
  --bulma-primary-s: 80% !important;
  --bulma-primary-l: 37% !important;
}
```
will change the global font size of the site and change the primary color (defined in terms of HSL (Hue, Saturation, and Lightness). 
(You can try the HSL colors on https://hslpicker.com/)

You can also change this variables at the component scope but then, it's not a real theme anymore, see details on [Bulma CSS Variables](https://bulma.io/documentation/features/css-variables/) and [Customizing Bulma with CSS variables](https://bulma.io/documentation/customize/with-css-variables/)

For knowing all the possible CSS Variables defined by Bulma, look at the [Bulma CSS File](https://cdn.jsdelivr.net/npm/bulma@1.0.1/css/bulma.css) and test them in your browser to see the effect.

