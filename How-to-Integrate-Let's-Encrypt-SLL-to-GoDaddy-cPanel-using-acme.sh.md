# Introduction

Hi, I Forked the Official repository such that I have control over what goes into my website. In the following steps I am using the path to this repository, You can use the official one as you wish...

# Pre-Request ( Alternative Option also available)

You need the following tools or information before starting the activity.

## PuTTY
Putty is an Open source tool for connecting with your Webhost, Here is the cPanel.
For More **PuTTY** details, Please refer to Link:- https://en.wikipedia.org/wiki/PuTTY

you can download the PuTTY from, 
   Line:- https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html

## Get Login Credentials
1. You can get your **Login ID** and **IP address** details from your cPanel. Refer Below Image
2. Make sure to enable SSH, By clicking on **manage** as shown below.
3. Click on cPanel Admin to go to the cPanel dashboard of your server.

![Selection](https://github.com/Open-Web-Development/Web_Wiki/blob/main/acme_Wiki/Ebable_SSH.PNG)

## Login using PuTTY
1. After installing PuTTY, Please open the same.
2. Provide your server IP address and keep port as *22* (you can see same while clicking **manage** for enabling enable SSH.
3. Click Open after updating the fields accordingly.
4. Now In PuTTY provide your cPanel user name and passwords. ( Please note passwords will not appear while typing).
![PuTTY](https://github.com/Open-Web-Development/Web_Wiki/blob/main/acme_Wiki/PuTTY.PNG)

## Use Terminal In cPanal
1. If in your cPanal terminal option present as shown below, Then please use it...
![cPanal terminal](https://github.com/Open-Web-Development/Web_Wiki/blob/main/acme_Wiki/CPanal_Termonal.PNG)

# LLS Certificate generation and Configuration

Please follow the below steps...

## New Limitations
1. Since Bewer version v3, acme.sh uses Zerossl as the default Certificate Authority (CA). Account registration (one-time) is required before one can issue new certs. 
  - To change default CA please follow Link:- https://github.com/acmesh-official/acme.sh/wiki/Change-default-CA-to-ZeroSSL
  - After Installation to switch letsencrypt as a default CA, as previous, Please use the below command..
    ```bash
     acme.sh --set-default-ca --server letsencrypt
    ```


## 1. Download "acme.sh" from git to your server and  Install from git.
 Run below comments from root folder after login using **PuTTY** or in Cpanel Terminal, 

```bash
git clone https://github.com/Open-Web-Development/acme.sh.git
cd ./acme.sh
./acme.sh --install
acme.sh --set-default-ca --server letsencrypt
```

>> Above Git repo is the one Forked in this Organization, You can go with the original one also, I did the same to avoid any auto-update.. 

The installer will perform 3 actions:

1. Create and copy `acme.sh` to your home dir (`$HOME`): `~/.acme.sh/`.
All certs will be placed in this folder too.
2. Create alias for: `acme.sh=~/.acme.sh/acme.sh`.
3. Create a daily cron job to check and renew the certs if needed. It could be better if you can set it for 1 Day...
4. Here I also set Default CA as letsencrypt one.



## 2. Issue a Certificate
Trigger following command, such that Let's Encrypt shall issue an SSL certificate, required to make your website secure using HTTPS.

1. Please give the full path where the website is hosted, after **-w** option.
2. Please give all domains and subdomain names after **-d** option, It's better to provide the name of the naked domain name (_like example.com_) also...
3. Here I am using **Webroot mode** , for other options please refer to Link:- https://github.com/acmesh-official/acme.sh/wiki/How-to-issue-a-cert
4. The parameter after **-w** option is the webroot folder where you host your website files. You *MUST have write access* to this folder.
5. The certs shall be placed in `~/.acme.sh/example.com/ ` folder ( newly created)
6. using --Forec to regenerate again if you already generate one a short while ago (Optional)...

6. **MUST Close the putty and reopen if you do not do so will get an error.** 

```bash
 acme.sh --force --issue -d example.com -d www.example.com -w /home/example/public_html
```



## 3. Install Certificate to Apache, 
1. Hear I am explaining only about the one used in GoDaddy cPanel and is Apache server, for Nginx pleaser refer general guideline in link:- https://github.com/Open-Web-Development/acme.sh/blob/master/README.md 
1. You **MUST use the below command** to copy the Certificate to the target files, **DO NOT use the Certificate** files in `~/.acme.sh/` folder, they are for internal use only, the folder structure may change in the future.
1. Also it will automatically be renewed after 60 or 90 days(depending on config | optional). **This point is Not sure whether work GoDaddy (Till date), For most of the shared hosting root access is not present for triggers `reloadcmd` option.. So any way try and follow next manual part (In 4th) where it will 
work.  

```bash
acme.sh --install-cert -d example.com \
--ca-file ca.cer \
--cert-file      example.com.cer  \
--key-file       example.com.key \
--fullchain-file fullchain.cer \
--reloadcmd     "service apache2 force-reload" 

```
> In Most of the GoDaddy shared servers you will get the below error as shown in the image.
![Server Error](https://github.com/Open-Web-Development/Web_Wiki/blob/main/acme_Wiki/3_Server%20Error.PNG)

> I Checked after 6 Months and found ** Certificate shall not renew in GoDaddy but understanding ( I am Not remembering) Maybe the above comment helped to create a **Cron Job**. If Not Please create one And Look like the one mentioned below, This help in generating the key every month, and we just needs to copy the same as mentioned below section...

![Cron Job](https://github.com/Open-Web-Development/Web_Wiki/blob/main/acme_Wiki/Cron%20Job.png)


## 4. Add Cron Job to Regenerate Certificate
1. I have observed the **Cron Job** mentioned above shall generate the certificate only once it gets expired...
2. So that means you need to generate the same manually if you want to update your website.  
3. So I created below **Cron Job** to Generate the certificate every month... using the bellow command...
```bash
cd "/home/example/.acme.sh/"  ; acme.sh --force --issue -d example.com -d www.example.com -w /home/example/public_html
```
4. Select the option as shown below for your website accordingly..
![Cron Job](https://github.com/Open-Web-Development/Web_Wiki/blob/main/acme_Wiki/Cron%20Job%20for%20Certificate%20Regen.png)

## 4. Add certificate Manually using cPanel.
1. This stem most probably needs to be repeated after 60 Days, Because in GoDaddy at present step 3 used to fail...
2. New certificate may regenerate because of a daily cron job.
3. Go to the path `/home/example/acme.sh` as shown below using cPanel
4. Click view for all below files and keep them open in separate tabs.
![Path](https://github.com/Open-Web-Development/Web_Wiki/blob/main/acme_Wiki/Folder%20Path.png)

5. Open the fields where we input the required keys for SSL, as shone below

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