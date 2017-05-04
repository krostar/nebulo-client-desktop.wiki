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
It contains the following functions that handles certificates and private and public keys:
* `EncodeCertificatePEM`: encodes a single x509 certficate to PEM
* `EncodePrivateKeyPEM`: encodes a single private key to PEM
* `ParseCertificatePEM`: parses and returns a PEM-encoded certificate
* `ParseCertificatePEMFromFile`: calls `ParseCertificatePEM` with the content of a file
* `ParsePrivateKeyPEM`: parses and returns a PEM-encoded private key.
* `VerifyCertificate`: checks for a certificate revocation
* `KeyPairFromFiles`: load files from path and return a certificate and a password key
* `RSAFromFiles`: load files from path and return a certificate and a password key
* `TLSCertificateFromFiles`: load files from path and return a TLS certificate
* `FingerprintSHA256`: returns the user presentation of the keys as unpadded base64 encoded sha256 hash.
* `PublicKeyAlgorithmToString`: returns a string representation of a `x509.PublicKeyAlgorithm`

### `csr.go`
It contains functions that handles certificate requests:
* `ParseCSR`: parses a PEM-encoded `PKCS #10` certificate signing request.
* `CheckCSRSignature`: verifies a signature made by the key on a CSR

## Crypto folder
`crypt.go` contains the functions to encrypt and decrypt messages.