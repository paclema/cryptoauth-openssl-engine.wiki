##Overview
When integrating the OpenSSL Engine for ATECC508A, you will follow these steps:

1. Download the OpenSSL Engine for ATECC508A code
1. Setup the ATECC508A driver communication (CryptoAuthLib HAL)
1. Modify platform.c for your platform and certificates
1. Run Tests

##Preparation
Download and build the OpenSSL Engine for ATECC508A [here](https://github.com/AtmelCSO/cryptoauth-openssl-engine/wiki/Linux:-Compile-OpenSSL-Engine-for-ATECC508A)

##Select Communication Protocol
- I2C for platform
- GPIO Single Wire
- UART Single Wire
- USB (AT88CK101 kit)

##Setup Hardware Abstraction Layer (HAL)
The driver, CryptoAuthLib, for ATECC508A has HAL support for many microprocessors and operating systems.  
CryptoAuthLib can be found here: http://www.atmel.com/tools/cryptoauthlib.aspx

###Implementing HAL
There are instructions in the CryptoAuthLib documentation to setup the HAL, see previous section.
If you are using the USB CDC kit to integrate to the ATECC508A, then you will need to add a udev discovery rule.
This discovery assumes a udev rule is active which renames the ATCK101 CDC device as a ttyATCA%n

The udev rule is:

      SUBSYSTEMS=="usb", ATTRS{idVendor}=="03eb", ATTRS{idProduct}=="2122", MODE:="0777", SYMLINK+="ttyATCA%n"

##Test the Communication
Once the communication has been setup, you will test it using the platform integration tests.

[ATECC508A Integration Tests](https://github.com/AtmelCSO/cryptoauth-openssl-engine/wiki/Tests:-ATECC508A-Platform-Integration)

##Provision the ATECC508A
The provisioning process found [here](http://www.atmel.com/tools/at88ckeccroot-signer.aspx) will produce source files that contain certificate templates.  These templates will be compiled into your project as described in the next section. 

During provisioning, the certificate information (public keys, signatures, etc) are written to the ATECC508.  This certificate information is combined with the certificate template to produce valid certificates for each device.

##Modify platform.c
The only file that you should need to modify when integrating the Engine into your platform.<br>
The following information is platform dependent:<br>

1. Hardware Abstraction Layer for [CryptoAuthLib](http://www.atmel.com/tools/cryptoauthlib.aspx)
1. Certificate information from [ATECC508A Provisioning](http://www.atmel.com/tools/at88ckeccroot-signer.aspx)
1. Platform encryption key used for encrypted bus communication
    1. Set the 'staticKey' variable to a unique random encryption key for each platform

Location of platform.c file:

    $/cryptoauth-openssl-engine/engine_atecc/engine_meth/



##Run Tests and Examples
- Run the [Platform Integration Tests](https://github.com/AtmelCSO/cryptoauth-openssl-engine/wiki/Tests:-ATECC508A-Platform-Integration) 
- Run the [OpenSSL Tests and Examples](https://github.com/AtmelCSO/cryptoauth-openssl-engine/wiki/Linux:-Compile-OpenSSL-Engine-for-ATECC508A)

