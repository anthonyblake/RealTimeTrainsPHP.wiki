If using WAMP server locally and the errorlog.txt output contains the message:

ssl certificate problem: unable to get local issuer certificate

The certificate needs to be downloaded and added to php.ini in 2 places:

https://curl.se/docs/caextract.html

`curl.cainfo="C:/wamp/cacert.pem"`

`openssl.cafile="C:/wamp/cacert.pem"`

***

Reference: https://stackoverflow.com/questions/28858351/php-ssl-certificate-error-unable-to-get-local-issuer-certificate