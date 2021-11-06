
# Introduction

  Below are the generic safety steps considered to protect Word press website from hackers.

# Change the WordPress Database Prefix to Improve Security

- Reference:- <https://www.wpbeginner.com/wp-tutorials/how-to-change-the-wordpress-database-prefix-to-improve-security/>
- Purpose:- This makes it easier for hackers to plan a mass attack by targeting the default prefix wp_. The smartest way you can protect your database is by changing the database prefix which is really easy to do on a site that you are setting up. But it takes a few steps to change the WordPress database prefix properly for your established site without completely messing it up.

## Change Table Prefix in wp-config.php

- Open your wp-config.php file which is located in your WordPress root directory. Change the table prefix line from wp_to something else like this wp_a123456_

- So the line would look like this, add following line in wp-config.php
```php
$table_prefix = 'r235_'; // Only numbers, letters, and underscores please!
```

Note: You can only change it to numbers, letters, and underscores.
>> Better to do same at the time of instalatation, else its very difficult to change every where, for the same please refer the reference provided...

# Generic Security

- Reference:- <https://www.wpbeginner.com/wordpress-security/>

## Disable File Editing [Not Used]

You can easily do this by adding the following code in your wp-config.php file.

```xml
 // Disallow file edit
define( 'DISALLOW_FILE_EDIT', true ); 
```

>> Note:- Not sure its Its impact of WP update and other plugins.

# Use WordFence for dollowing additional protections

## Limit Login Attempts

## Add Two Factor Authentication

# Password Protect WordPress Admin and Login Page

- Reference:- <https://www.wpbeginner.com/wp-tutorials/how-to-password-protect-your-wordpress-admin-wp-admin-directory/>
- Its Very useful, Insted of doing protection in Wordpress level Now we adding additional layer of protection over via server before login.
- Needs to update via C-Panel "Directory Privicy" Application.
  - First once reached required folder, Please tick option for protect the folder with pasword and the save.
  - Then click on Back button, Then you will see the option for add user name and pasword.
  - Ass ass much user name and pasword required ofr providing the separate access.
  - Now onwards it will ask for server level pasword before login..
- Do same for following folders:-
  1. wp-admin

## 404 Error or a Too many redirects error

- Well this can happen depending on how your server is configured. To fix this issue, open your main WordPress **.htaccess** file and add the following code there before the WordPress rules start.
- Its better to add because will avoid the load in Wordpress processing insted server will handler same.

```xml
   ErrorDocument 401 default
```

- Well there you have it. Now you have double authentication for your WordPress admin area. This is a good alternative to limiting wp-admin access by IP address.
- In My case added in File \http_Public_htaccess__Files\htaccess_Current\.htaccess

## How to fix the Admin Ajax Issue [Not Used]

- Its required only if Jetpack being used.. Or any such services
- If you password protect your WordPress Admin directory, then it will break the Ajax functionality in the front-end (if it is being used). In our case, we don’t have any plugins that is using ajax in the front-end. But if you do, then here is how you fix that issue.
- Open the .htaccess file located in your /wp-admin/ folder (This is NOT the main .htaccess file that we edited above).
- In the wp-admin .htaccess file, paste the following code:

```xml
<Files admin-ajax.php>
    Order allow,deny
    Allow from all
    Satisfy any 
</Files>
```

- In My case going forward Not planning to use...

# Changes in Main .htaccess File

## Disable WordPress XML-RPC with .htaccess

- Reference:- <https://www.wpbeginner.com/plugins/how-to-disable-xml-rpc-in-wordpress/>
- Reference 1:- <https://blogvault.net/wordpress-disable-xmlrpc/>
- While the above solution is sufficient for many, it can still be resource intensive for sites that are getting attacked. In those cases, you may want to disable all xmlrpc.php requests from the **.htaccess** file before the request is even passed onto WordPress.
- Simply paste the following code in your **.htaccess** file:

  ```xml
  # Block WordPress xmlrpc.php requests
  <Files xmlrpc.php>
  order deny,allow
  deny from all
  allow from xxx.xxx.xxx.xxx
  </Files>
  ```

>>If you would like to retain XML-RPC from a particular IP, replace ‘xxx.xxx.xxx.xxx’ with your IP address, Otherwise, you can simply delete this line.

## Restrict Access to Your .htaccess file[May Not Required]

- Restrict the access to .htaccess in html public
- It may affect the WP Instalatation, So Please consider after only..
- Add following code snit for same, if required.
  
  ```xml
  <files ~ "^.*\.([Hh][Tt][Aa][Cc][Cc][Ee][Ss][Ss])">
  order allow,deny
  deny from all
  satisfy all
  </files>
  ```
  
## For Stop WordPress Directory Browsing

- Avoid any one to see the files / folder available in server
- Add following code snit for same, if required.
  
  ```xml
  Options -Indexes
  ```

## Restrict Access to Your wp-config.php

- Restrict the access to wp-config.php in html public
- It may affect the WP Instalatation, So Please consider after only..
- Add following code snit for same, if required.
  
  ```xml
  <files wp-config.php>
  order allow,deny
  deny from all
  </files>
  ```

# Changes in Main .htaccess File Before Instalatation

- Please Remove below scrits once you concluded to make site public.
- Add script to block Access while seting up the WP site, Remove below block after set up completed.
- Some Time IT get change in that case correct same via FTP or C-Panel, to check Ip address I use <https://www.whatsmyip.org/>

```php
order deny,allow
deny from all
allow from <your ip>
#Replace the ‘<your ip>’ with your own IP address. You can find this out by visiting a site like
```

