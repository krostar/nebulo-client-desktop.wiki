## Key Exchange
The TLS Handshake Protocol will be implemented for the key exchange component.
![](https://www.ibm.com/support/knowledgecenter/en/SSFKSJ_7.1.0/com.ibm.mq.doc/sy10660a.gif)

Figure: TLS Handshake Protocol              

Source: IBM


## Encryption
The message will be encrypted with AES cipher with IV. An HMAC tag will be generated from the AES ciphertext. The concatenated AES and HMAC keys will be encrypted with RSA cipher with OEAP padding. Everything will be put into a JSON object and sent to the server database.
![](https://raw.githubusercontent.com/AmyYang96/Nebulo-Client/2463130ad5cf8a51b8341c684c9c7ec6f9b9ae36/Encryptor%20flowchart.png)

Figure: Encryptor Flowchart

## Decryption
The JSON object is separated and each ciphertext is decrypted. A new HMAC tag is generated again with the AES ciphertext. The new and old HMAC tags are compared to check for message integrity that nothing has been changed. If the tags are equal, then the ciphertext is decrypted.
![](https://raw.githubusercontent.com/AmyYang96/Nebulo-Client/79dc897504e2aa2c2bf21354167a05d2ece713a4/2Decryptor%20flowhart.png)

Figure: Decryptor Flowchart