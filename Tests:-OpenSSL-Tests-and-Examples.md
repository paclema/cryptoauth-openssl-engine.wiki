The default configuration is built for the The Atmel CryptoAuthentication™ AT88CK590 Demo-evaluation Kit (http://www.atmel.com/tools/AT88CK590.aspx) connected to a Linux server over a USB port.

# Testing Hardware Only #
* See the [Platform Integration Tests](https://github.com/AtmelCSO/cryptoauth-openssl-engine/wiki/Tests:-ATECC508A-Platform-Integration) for testing the communication wiith the ATECC508A

# The Engine Regression Test #

    cd my_cryptoauth/scripts
    ./run_tests

# Individual Examples #
There are few examples available. The user can use the OpenSSL command-line interface or the C-code API based on the Atmel Certificate Authority (Atmel CA), Homut ECDSA CA, Homut RSA CA, or the user private CA. 

## Certificate Authorities ##

### Homut Keys and Certificates ###
By default just Homut Certificate Authority are available in the certstore tree (no root private key provided). 
The user can use it as is:

    cd my_cryptoauth/scripts
    NEW_KEY=1 ./run_cert_serv.sh
    NEW_KEY=1 ./run_cert_client.sh
    NEW_KEY=1 ./run_rsa_ca.sh

Note that also USE_WWW=1 may be used for the certificate generation. It will create user-type server certificates (CA:false) that should be used with web servers. However to test ECDH ciphers this variable must be undefined or set to 0 (ECDHE ciphers can be tested with any certificate).

### The User Keys and Certificates ###
The user can generate his/her own CA:

    cd my_cryptoauth/scripts
    COMPANY=username NEW_ROOT=1 NEW_KEY=1 ./run_cert_serv.sh
    COMPANY=username NEW_ROOT=1 NEW_KEY=1 ./run_cert_client.sh
    COMPANY=username NEW_ROOT=1 NEW_KEY=1 ./run_rsa_ca.sh

### Atmel CA ###
It is recommended to obtain the ATECC508 hardware with pre-programmed Atmel CA and the device private key and certificate [XXX: need to explain how and benefits of it]. (Note that even with the pre-programmed Atmel CA the user still can use either Homut or the user CA.)

On the first run the user must extract certificates and key pointers from the hardware to make it available to the OpenSSL:

    cd my_cryptoauth/scripts
    NEW_KEY=1 ./run_extract_certs.sh

Also generate the Homut CA to tests against it:

    NEW_KEY=1 ./run_cert_serv.sh
    NEW_KEY=1 ./run_cert_client.sh

## Command Line Examples ##
All examples are built to show the client-server connection using different TLS1.2 ciphers. 
Open two terminals: one for the server, second for the client.

See the my_cryptoauth/scripts/TestMatrix.xlsx spread sheet for all supported combinations and supported ciphers.
//XXX: running examples; env variables descriptions

## Web Server Examples ##
Explained on a separate page: [Web Server For The Web Browser](https://github.com/AtmelCSO/cryptoauth-openssl-engine/wiki/Web-Server-For-The-Web-Browser)