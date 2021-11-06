# Introduction

Hi I Forked the Official repository such that I have control over what goes in to my website. In following steps I am using the path to this repository, You can use official one as you wish...

# Pre-Request

You needs following tools or information before starting the activity.

## PuTTY
Putty is a Open source tool for connecting with your your Webhost, Here the cPanel.
For More **PuTTY** details, Please refer Link:- https://en.wikipedia.org/wiki/PuTTY

you can download the PuTTY from, 
   Line:- https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html

## Get Login Credentials
1. You can get your **Login ID** and **IP address** details from you cPanel. Refer Below Image
2. Make sure to enable SSH, By clicking on **manage** as shown below.
3. Click on cPanel Admin to go to cPanel dashboard of your server.

![Selection](https://github.com/Open-Web-Development/Web_Wiki/blob/main/acme_Wiki/Ebable_SSH.PNG)

## Login using PuTTY
1. After install PuTTY, Please open same.
2. Provide your server IP address and keep port as *22* (you can see same while click **manage** for enabling enable SSH.
3. Click Open after updating the fields accordingly.
4. Now In PuTTY provide your cPanel user name and passwords. ( Please note passwords will not appear while typing).
![PuTTY](https://github.com/Open-Web-Development/Web_Wiki/blob/main/acme_Wiki/PuTTY.PNG)

## LLS Certificate generation and Configuration

Please follow the below steps...

### 1. Downloads "acme.sh" from git to your server and  Install from git.
 Run below comments from root folder after login using **PuTTY**

```bash
git clone https://github.com/Open-Web-Development/acme.sh.git
cd ./acme.sh
./acme.sh --install
```

>> Above Git repo is the one Forked in this Organization, You can go with original one also , I did same to avoid any auto update.. 

The installer will perform 3 actions:

1. Create and copy `acme.sh` to your home dir (`$HOME`): `~/.acme.sh/`.
All certs will be placed in this folder too.
2. Create alias for: `acme.sh=~/.acme.sh/acme.sh`.
3. Create daily cron job to check and renew the certs if needed. It could be better if you can set it for 1 Day...





### 2. Issue a Certificate
Triger following command, such that Let's Encrypt shall issue a SSL certificate, required to make your website secure using https.

1. Please give full path where website is hosted, after **-w** option.
2. Please give all domains and subdomain names after **-d** option, It's better to provide name of naked domain name (_like example.com_) also...
3. Here I am using **Webroot mode** , for other options please refer Link:- https://github.com/acmesh-official/acme.sh/wiki/How-to-issue-a-cert
4. The parameter after **-w** option is the web root folder where you host your website files. You *MUST have write access* to this folder.
5. The certs shall be placed in `~/.acme.sh/example.com/ ` folder ( newly created)

6. **MUST Close the putty and reopen if you do not do so will get an error.** 

```bash
 acme.sh --issue -d example.com -d www.example.com -w /home/example/public_html
```



### 3. Install Certificate to to Apache, 
1. Hear I am explaining only about one used in GoDaddy cPanel and is Apache server, for Nginx pleaser refer general guideline in link:- https://github.com/Open-Web-Development/acme.sh/blob/master/README.md 
1. You **MUST use below command** to copy the Certificate to the target files, **DO NOT use the Certificate** files in `~/.acme.sh/` folder, they are for internal use only, the folder structure may change in the future.
1. Also it will automatically renewed after 60 or 90 days(depend on config | optional). **This point is Not sure whether work GoDaddy (Till date), For most of the shared hosting root access is not present for triggers `reloadcmd` option.. So any way try and follow next manual part (In 4th) there it will 
work.  

```bash
acme.sh --install-cert -d example.com \
--ca-file ca.cer \
--cert-file      example.com.cer  \
--key-file       example.com.key \
--fullchain-file fullchain.cer \
--reloadcmd     "service apache2 force-reload" 

```
> In Most of the GoDaddy shared server you will get below error as shown in image.
![Server Error](https://github.com/Open-Web-Development/Web_Wiki/blob/main/acme_Wiki/3_Server%20Error.PNG)

> I Checked after 6 Month and found ** Certificate shall nor renew in GoDaddy but understanding ( I am Not remembering) May be above comment helped to create a **Cron Job**. If Not Please create one And Look like one mentioned below, This help in generating the key every month, and we just needs to copy same as mentioned in below section..

![Cron Job](https://github.com/Open-Web-Development/Web_Wiki/blob/main/acme_Wiki/Cron%20Job.png)

### 4. Add certificate Manually using cPanel.
1. This stem most probably needs to repeat after 60 Days, Because in GoDaddy at present step 3 use to fail..
2. New certificate may regenerate because of daily cron job.
3. Go to path `/home/example/acme.sh` as shown below using cPanel
4. Click view for all below files and keep open in separate tabs.
![Path](https://github.com/Open-Web-Development/Web_Wiki/blob/main/acme_Wiki/Folder%20Path.png)

5. Open the fields where we inputs the required keys for SSL, as shone below

![SSL key](https://github.com/Open-Web-Development/Web_Wiki/blob/main/acme_Wiki/SSL_Selection.png)

6. Select Domain,
7. Copy full content of the file in to the respective field. **Please make sure to copy entire content of each file.**
    * Certificate: (CRT) ==> copy content of  `example.com.cer` file
    * Private Key (KEY)  ==> copy content of  `example.com.key` file
    * Certificate Authority Bundle: (CABUNDLE)  ==> copy content of  `ca.cer` file
![Copy](https://github.com/Open-Web-Development/Web_Wiki/blob/main/acme_Wiki/Copy_Locatation.png)

8. Now select **Install Certificate**, And you can see a Pope-up saying its successful.. 

> Note:- Foe WordPress website, please make sure to change site address to _https://www.example.com/_ , else will not work..

Hope Its helpful ....