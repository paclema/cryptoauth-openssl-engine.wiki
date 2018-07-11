Most ECDH(E)-ECDSA and ECDHE-RSA cipher suites are supported with the OpenSSL Engine for ATECC508A implementation.  Both secure key storage and Secure Execution Environment (SEE) are used for all Elliptic Curve Cryptography (ECC) operations.  The private ECC keys are never exposed.<br>
  The OpenSSL cipher suites that have been verified are:

    ECDH-ECDSA-AES128-SHA
    ECDH-ECDSA-AES128-SHA256
    ECDH-ECDSA-AES128-GCM-SHA256
    ECDHE-ECDSA-AES128-SHA
    ECDHE-ECDSA-AES128-SHA256
    ECDHE-ECDSA-AES128-GCM-SHA256

    ECDHE-RSA-AES128-SHA
    ECDHE-RSA-AES128-SHA256
    ECDHE-RSA-AES128-GCM-SHA256
    ECDHE-RSA-AES256-SHA

for reference see the following cipher suite RFCs.

    [RFC5289](http://tools.ietf.org/html/rfc5289)
    TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA256
    TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256
    TLS_ECDH_ECDSA_WITH_AES_128_CBC_SHA256
    TLS_ECDH_ECDSA_WITH_AES_128_GCM_SHA256

    TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA256
    TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256

    [RFC7251](http://tools.ietf.org/html/rfc7251)
    TLS_ECDHE_ECDSA_WITH_AES_128_CCM

    [RFC4492](http://tools.ietf.org/html/rfc4492)
    TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA
    TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA
    TLS_ECDH_ECDSA_WITH_AES_128_CBC_SHA
