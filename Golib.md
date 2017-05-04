[Golib](https://github.com/krostar/nebulo-golib) is a library of functions to use both in our server and client. 

# Log folder
The code in  this folder handles error logging.

# Provider folder
The code in  this folder handles the mysql provider.

# Tools folder
## Cert folder
This folder contains code that have functions to handle certificates that include  loading certificates, making certificate requests, and other functions.
### `ca.go`
It contains the function to revoke the user's certificate.

### `cert.go`
It contains the following functions:
* `EncodeCertificatePEM`: encodes a single x509 certficates to PEM
* `EncodePrivateKeyPEM`: encodes a single private key to PEM
* `ParseCertificatePEM`: parses and returns a PEM-encoded certificate
* `ParseCertificatePEMFromFile`: calls `ParseCertificatePEM` with the content of a file
* `ParsePrivateKeyPEM`: parses and returns a PEM-encoded private key.
* `VerifyCertificate`: checks for a certificate revokation
* `KeyPairFromFiles`: load files from path and return a certificate and a password key


## Crypto folder