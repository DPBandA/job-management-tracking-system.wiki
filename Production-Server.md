# System Administration
Jakarta web applications can be hosted on a cloud server with the Ubuntu operating system and managed with the [Webmin](https://webmin.com/index.html) system administration web application. Setup of Webmin on Debian based Linux operating systems such as Ubuntu can be found [here](https://webmin.com/deb.html).

# Webmin Configuration
SSL encryption should be configured under the Let's Encrypt tab by requesting a certificate with a renewal period of at least 3 months. Two-Factor Authentication (2FA) should be configured with Google Authenticator. The Webmin user that is logged on must also enable 2FA.

# Payara Application Server
To install Payara Server on Ubuntu, you can follow these steps. As of my last knowledge update in September 2021, these steps should work. Keep in mind that there might have been updates or changes since then.

1. **Update Packages**:
   It's always a good practice to update your package repositories before installing any new software. Open a terminal and run:

   ```bash
   sudo apt update
   sudo apt upgrade
   ```

2. **Install Java**:
   Payara Server requires Java to run. You can install OpenJDK, which is an open-source implementation of Java, using the following command:

   ```bash 
   e.g. sudo apt install openjdk-17-jdk
   ```

   Verify that Java has been installed by running:

   ```bash
   java -version
   ```

3. **Download Payara Server**:
   Visit the official Payara Server download page (https://www.payara.fish/downloads) to get the link to the latest version. Alternatively, you can use the `wget` command to download it directly from the terminal. Replace the link below with the actual download link:

   ```bash
   wget https://downloads.payara.fish/payara-server-full-<version>.zip
   ```

4. **Extract Payara Server**:
   Once the download is complete, unzip the downloaded archive using the following command. Replace `<version>` with the actual version number you downloaded:

   ```bash
   unzip payara-server-full-<version>.zip
   ```

5. **Configure Domain and Start Payara Server**:
   Navigate to the extracted directory:

   ```bash
   cd payara<version>
   ```

   Create a new domain:

   ```bash
   bin/asadmin create-domain --domaindir ~/payara<version>/glassfish/domains yourdomainname
   ```

   Start the Payara Server domain:

   ```bash
   bin/asadmin start-domain yourdomainname
   ```

6. **Access Payara Server Admin Console**:
   You can access the Payara Server Admin Console by opening a web browser and entering the following URL:

   ```
   http://localhost:4848
   ```

   You can log in using the admin credentials you provided during domain creation.

7. **Payara Server as a Service**:

   To run Payara Server as a service on Ubuntu read this [blog post](https://blog.payara.fish/running-payara-server-as-a-service-added-support-for-systemd-on-linux). 

# Apache Webserver
Install the Apache webserver using Webmin. Setup the required virtual servers. For example, create a server with Document root /var/www/html/main, Server Name srvr.dpbennett.com.jm and Port 80. However, the port for the default virtual server should be changed to say 90 so that the Glassfish/Payara application server can be run on port 80.

Setup redirect in the head tag of the index.html file as follows: 
`<meta http-equiv="refresh" content="5;url=destination_page.html">`

The Apache webserver service should be disabled if Payara will be run on port 80. 

# PHP
Install PHP with `sudo apt install php`. Install the Apache PHP module with `sudo apt install libapache2-mod-php`. Enable the PHP module with Webmin through `Apache Webserver` -> `Global configuration` -> `Configure Apache Modules`.
# MySQL
Install the MySQL database server with Webmin. Create a user with `User Permissions` and grant the user all permissions. Create a general purpose database. For example, create a database called dpba that can be used to store WordPress tables.

# WordPress
Prepare the web space as follows:
## Install WordPress
Change to your home directory and download the latest version of WordPress with the following command:

`$ curl https://wordpress.org/latest.tar.gz -o wordpress.tar.gz`

Next, we unpack the tarball. We can unpack it here and then move the required files and directories to
the web root, or we can unpack it directly to the web root. We’ll do the latter by telling tar to strip the first
directory component from the archive and specifying a target directory using the -C option. For example:

`$ sudo tar -xz --strip-components=1 -C /var/www/html/main/ -f wordpress.tar.gz`

## Managing Web Site Contents
Start by creating a group called www to which we will add any users who need to be able to modify
the web site installations, and we’ll add ourselves to that group. We can override the default umask for this
group via the -K parameter. For example:

`$ sudo groupadd -K UMASK=0002 www`

`$ sudo usermod -G www dbennett`

Once we log out and log back in, the group membership change will be active.

Next, we’ll change the ownership and permissions of the website directory (e.g. /var/www/html/main) and any directories it contains so the www group has full access to it.

`$ sudo chgrp -R www /var/www/html/main`

`$ sudo chmod u+rwx,g+srwx,o+rx /var/www/html/main`

Instead of the full permission string, we could have also specified octal mode 2775. On CentOS, the
web server runs as the apache user, and on Ubuntu it runs as www-data, you will need to chown the file and
directory as required.

`$ sudo chown www-data -R /var/www/html/main`

With the site content in the correct location, we can now point our web browser at website address such as dpbennett.com.jm/wp-admin/install.php. This will allow us to start the web-based installation process.

## Email Server
Install the FluentSMTP by [FluentSMTP & WPManageNinja Team](https://fluentsmtp.com/) plugin. Configure Gmail/Google Workspace API Settings by [checking the documentation](https://fluentsmtp.com/docs/connect-gmail-or-google-workspace-emails-with-fluentsmtp/) or [watching the video tutorial](https://www.youtube.com/watch?v=_d78bscNaX8) to create API keys at Google.

# Example Install and SSL Setup
Install certbot using the instructions found [here](https://certbot.eff.org/instructions).

Setup SSL for a domain using the command `sudo certbot --apache`.

## Generate Payara Server Certificates 
- Stop the Payara service
- Stop the Apache server
- Generate the certificates: e.g. sudo certbot certonly --standalone -d dpbennett.com.jm -d srvr.dpbennett.com.jm -d adassa.com.jm -d store.adassa.com.jm -d blog.adassa.com.jm -d jmts.adassa.com.jm -d consult.adassa.com.jm -d saas.adassa.com.jm
- Convert keys to a pkcs.p12 file: e.g. sudo openssl pkcs12 -export -in /etc/letsencrypt/live/srvr.dpbennett.com.jm/fullchain.pem -inkey /etc/letsencrypt/live/srvr.dpbennett.com.jm/privkey.pem -out pkcs.p12 -name letsencrypt
- Convert pkcs.p12 file to a keystore: e.g. sudo keytool -importkeystore -deststorepass changeit -destkeypass changeit -destkeystore letsencrypt.jks -srckeystore pkcs.p12 -srcstoretype PKCS12 -srcstorepass changeit
- Copy the keytore to $PAYARA_HOME/glassfish/domains/domain1/config.
- Start the Payara service
- Configure Payara to use the keystore by navigating to Configurations-> server-config ->HTTP Service -> Network Listeners - > http-listener-2 (listener 2 is for HTTPS). Select the SSL tab and set the keystore for "admin and server". Restart Payara. NB: If the SSL tab does not show for admin-listener run the code `asadmin set configs.config.server-config.network-config.protocols.protocol.admin-listener.ssl.cert-nickname=letsencypt`

Secure the Payara application server using the documentation found [here](https://docs.payara.fish/community/docs/documentation/payara-server/server-configuration/ssl-certificates.html).

# LDAP Server
Install and configure the LDAP Server using Webmin. 

## Example Configuration

Configure the server as follows:

`Root DN for LDAP database: e.g. dc=dpbennett,dc=com,dc=jm`

`Administration login DN: cn=admin,dc=dpbennett,dc=com,dc=jm`

The adminstrator password should be changed as necessary. Apply the changes when done.

Create a tree with the distinguished name `dc=dpbennett,dc=com,dc=jm`. Apply the changes when done.

NB: If an error message about Net::LDAP module comes up, select the link on the page to automatically install the module.

In the OpenLDAP Server Configuration section in Webmin, click the Generate SSL Certificate button to secure the server with TLS.

NB: May have to add the JVM option: `--add-opens=java.naming/com.sun.jndi.ldap=ALL-UNNAMED` to the Payara application server if LDAP authentication fails.

## Create the LDAP Directory Tree in Webmin

After configuring the LDAP database suffix and administrator DN in Webmin, use the **Create Tree** link to create the initial directory tree for the configured domain, if it does not already exist.

For example, the JMTS LDAP base DN is:

`dc=dpbennett,dc=com,dc=jm`

**Verify the directory tree before connecting JMTS:**

```bash
ldapsearch -x -LLL -H ldap://localhost \
  -D "cn=admin,dc=dpbennett,dc=com,dc=jm" -W \
  -b "dc=dpbennett,dc=com,dc=jm" \
  -s base "(objectClass=*)" dn objectClass
```

The search should return the base DN and its object classes.

**Troubleshooting:** If JMTS reports `javax.naming.NameNotFoundException` with LDAP error code 32 (`No Such Object`) when creating a user, verify that the configured base DN actually exists in the LDAP directory. A configured database suffix does not, by itself, guarantee that the corresponding directory entry exists.

Do not recreate the database or delete existing entries before inspecting the LDAP configuration and contents.

# Firewall
Setting up a firewall on Ubuntu can be accomplished using the built-in firewall management tool called "UFW" (Uncomplicated Firewall). UFW provides a simplified interface for managing iptables, which is the default firewall management tool for Linux systems. Here's a step-by-step guide on how to set up a basic firewall using UFW on Ubuntu:

**Step 1: Check UFW Status**
Check if UFW is installed and enabled by default. Open a terminal and run the following command:

```bash
sudo ufw status
```

If UFW is not installed, you can install it using:

```bash
sudo apt-get update
sudo apt-get install ufw
```

**Step 2: Configure Firewall Rules**
Here's a basic example of how to configure UFW to allow essential services like SSH and enable the firewall:

1. Allow SSH (assuming you are using SSH to manage your server):
   
   ```bash
   sudo ufw allow OpenSSH
   ```

2. Enable the firewall:

   ```bash
   sudo ufw enable
   ```

3. Check the status to ensure the rules are applied:

   ```bash
   sudo ufw status
   ```

**Step 3: Additional Rules**
You can add rules to allow or deny specific services or ports. Here are a few examples:

- Allow HTTP (port 80):

  ```bash
  sudo ufw allow 80/tcp
  ```

- Allow HTTPS (port 443):

  ```bash
  sudo ufw allow 443/tcp
  ```

- Deny a specific port (for example, block port 22):

  ```bash
  sudo ufw deny 22/tcp
  ```

**Step 4: Advanced Configuration**
UFW also supports more advanced configurations, such as allowing or denying traffic from specific IP addresses, setting up port ranges, and specifying protocols. Here are a few examples:

- Allow traffic from a specific IP address:

  ```bash
  sudo ufw allow from 192.168.1.100
  ```

- Allow a range of ports:

  ```bash
  sudo ufw allow 3000:4000/tcp
  ```

- Allow a specific protocol (e.g., UDP):

  ```bash
  sudo ufw allow 53/udp
  ```

**Step 5: Disable and Remove Rules**
If you need to disable or delete rules, you can use the following commands:

- To disable UFW:

  ```bash
  sudo ufw disable
  ```

- To delete a rule:

  ```bash
  sudo ufw delete allow 80/tcp
  ```

Remember that improper firewall rules can lock you out of your system or disrupt network services. Always be cautious when making changes.

Please adapt these steps to your specific needs and the services you are running on your Ubuntu system. It's a good practice to read the UFW documentation or refer to official sources for more in-depth configuration options and security considerations.
