##Overview
The following contains instructions that ensure a proper hardware integration to the ATECC508A device.
  
##Preparation
Download and Build the OpenSSL Engine for ATECC508A.
Instructions can be found [here](https://github.com/AtmelCSO/cryptoauth-openssl-engine/wiki/Linux:-Compile-OpenSSL-Engine-for-ATECC508A)

##Run ecc-test-main
In the /engine_atecc sub-directory, you should find the ecc-test-main executable. 

Execute this project using the following:

      cd engine_atecc
      ./ecc-test-main

##Expected Output
The certificate based tests will fail unless you have provisioned the ATECC508A to use certificates.  Instructions for certificate provisioning can be found [here](http://www.atmel.com/tools/at88ckeccroot-signer.aspx)

    atcatls_tests.c
    :147:test_atcatls_get_sn
    :PASS

    atcatls_tests.c
    :150:test_atcatls_config_default
    :PASS

    atcatls_tests.c
    :153:test_atcatls_random
    :PASS

    atcatls_tests.c
    :156:test_atcatls_init_finish
    :PASS

    atcatls_tests.c
    :157:test_atcatls_init_enc_key
    :PASS

    atcatls_tests.c
    :160:test_atcatls_create_key
    :PASS

    atcatls_tests.c
    :161:test_atcatls_sign
    :PASS

    atcatls_tests.c
    :162:test_atcatls_verify
    :PASS

    atcatls_tests.c
    :163:test_atcatls_ecdh
    :PASS

    atcatls_tests.c
    :164:test_atcatls_ecdhe
    :PASS

    atcatls_tests.c
    :165:test_atcatls_calc_pubkey
    :PASS

    atcatls_tests.c
    :166:test_atcatls_read_pubkey
    :PASS

    atcatls_tests.c
    :168:test_atcatls_verify_cert_chain
    :PASS

    atcatls_tests.c
    :169:test_atcatls_ca_pubkey_write_read
    :PASS

    atcatls_tests.c
    :170:test_atcatls_get_ca_cert
    :PASS

    atcatls_tests.c
    :172:test_atcatls_enc_write_read
    :PASS

    atcatls_tests.c
    :173:test_atcatls_enc_rsakey_write_read
    :PASS

    -----------------------
    17 Tests
    0 Failures
    0 Ignored
    OK