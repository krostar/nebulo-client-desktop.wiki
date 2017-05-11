## Key Exchange
The TLS Handshake Protocol will be implemented for the key exchange component.
![](https://www.ibm.com/support/knowledgecenter/en/SSFKSJ_7.1.0/com.ibm.mq.doc/sy10660a.gif)

Figure: TLS Handshake Protocol              

Source: IBM


## Encryption
The message will be encrypted with AES cipher with IV. An HMAC tag will be generated from the AES ciphertext. The concatenated AES and HMAC keys will be encrypted with RSA cipher with OEAP padding. Everything will be put into a JSON object and sent to the server database.
![](https://github.com/AmyYang96/Nebulo-Client/blob/master/Encryptor2.png?raw=true)

Figure: Encryptor Flowchart

## Decryption
The JSON object is separated and each ciphertext is decrypted. A new HMAC tag is generated again with the AES ciphertext. The new and old HMAC tags are compared to check for message integrity that nothing has been changed. If the tags are equal, then the ciphertext is decrypted.
![](https://raw.githubusercontent.com/AmyYang96/Nebulo-Client/b91eaac686679d3dbf482ab9d8168af09bf1a223/Decryptor2%20flowhart.png)

Figure: Decryptor Flowchart