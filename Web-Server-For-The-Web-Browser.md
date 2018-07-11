# Generate Server Certificate #
In this project we use 3 different Certificate Authorities (CA): Homut (ECDSA), Homut RSA, and Atmel CA (ECDSA). Generate a certificate that you are planning to use (it is OK to generate all three in once). Use the machine IP address or its hostname for the COMMON_NAME. You also can use "localhost" or "127.0.0.1" for the common name if the browser is running on the same machine.

* COMMON_NAME="127.0.0.1" NEW_KEY=1 USE_WWW=1 ./run_rsa_ca.sh
* COMMON_NAME="127.0.0.1" NEW_KEY=1 USE_WWW=1 ./run_cert_serv.sh
* NEW_KEY=1 ./run_extract_certs.sh

Note that USE_WWW=1 instructs the scripts to generate user-type certificates (CA:false). Browsers will complain otherwise.

# Browser Setup #
To test the web server, the browser should know the root certificate of used CA (Homut, Homut RSA, and Atmel CA). Please follow the following steps:

## Google Chrome ##
* From the menu select Edit->Preferences (or push the "Customize and Control Google Chrome" button on the right of the URL edit box, then select "Settings")
* Scroll down to the "Show advanced settings..." link and select it.
* In the HTTPS/SSL section push the "Manage Certificates..." button.
* Select the "Authorities" tab then push the "Import..." button.
* Select a root certificate from the "<project>/certstore/trusted" directory: AT_root.pem, homut_root.crt, or homut_rsa_root.crt. Select at least this trust setting: "Trust this certificate for identifying websites". It is recommended to repeat this step for each root certificate.

## Mozilla Firefox ##
* From the menu select Edit->Preferences (or push the "Open Menu" button in the right top corner, then select "Preferences")
* Select "Advanced" from the sidebar menu then the "Certificates" from the top menu bar.
* Push the "View Certificates..." button.
* Select the "Authorities" tab then push the "Import..." button.
* Select a root certificate from the "<project>/certstore/trusted" directory: AT_root.pem, homut_root.crt, or homut_rsa_root.crt. Select at least this trust setting: "Trust this certificate for identifying websites". It is recommended to repeat this step for each root certificate.

## MAC Safari ##
* In the Finder select Applications -> Utilities -> Keychain Access.app
* Select "System" from the Keychains and "Certificates" from the Category
* Use the "+" button at the bottom to select a root certificate.

# Web Server Start Using OpenSSL cli #
## Port Setup ##
From a terminal open a TCP/IP port:

* sudo /sbin/iptables -A INPUT -m state --state NEW -m tcp -p tcp --dport 49917 -j ACCEPT

## Run a server ##
### Homut ECDSA CA ###
From a terminal start the Homut ECDSA server

* USE_WWW=1 USE_ENGINE=1 ./run_server.sh

### Homut RSA CA ###
From a terminal start the RSA server

* USE_WWW=1 USE_ENGINE=1 USE_RSA=1 ./run_server.sh

### Atmel ECRSA CA ###
* USE_WWW=1 USE_ENGINE=1 USE_ATMEL_CA=1 ./run_server.sh

# Web Browser Command #
Type in a web browser the https address replacing "127.0.0.1" with the COMMON_NAME assigned while generating the certificate:

* https://127.0.0.1:49917

It may take some time to update the browser window. Be patient. You can open several sessions using different browsers. Note that the "Master-Key" will be different.

(!) Note that the Atmel CA does not provide a way to specify the server Common Name. The browser will display the "This Connection is Untrusted" screen for "Firefox" or "Your Connection is not private" for "Chrome". Add the exception as follow:
## Google Chrome ##
Select the "Advanced" link. You should see the following message: "This server could not prove that it is 127.0.0.1; its security certificate is from OpenSSL Dev ATECC508A Device." If the message is different then try to debug this issue.

## Mozilla Firefox ##
Select "I Understand the Risks" then push the "Add Exception..." button. If the "Certificate Status" is showing the "Wrong Site" only then push the "Confirm Security Exception" button. If there is another reason then try to debug this issue.

## MAC Safari ##
A message box will pop up: Safari can't verify the identity of the website "192.168.11.108". Push the "Show Certificate" button. The "This certificate is not valid (host name mismatch)" message is OK: push "Continue".
