# Introduction
Nebulo is an end-to-end chat application that seeks to protect users’ private messages through various security measures. This desktop application will be written in Golang.

# Adversary model
To consider the worst case scenario, we are assuming that the adversary is a chosen-ciphertext adversary, who can encrypt and decrypt any message.

# List of all possible attacks and solutions
* Someone is spying physically
    * No solution
* ISP give wrong address to our servers via DNS
    * Solution: application has to verify the server is a certified server
* DNS load balancer give wrong address to our servers via DNS
    * Solution: application has to verify the server is a certified server
* API server is down
    * Solution: API server is scalable and our infrastructure is thought to be scalable
* Someone replace our API with another on our server
    * Solution: application has to verify the server is a certified server
* Someone is spying on our private network
    * Solution: every service has to communicate with SSL / TLS
* Someone steal our database/storage server
    * Solution: encrypt database
* User pretends to be someone he is not
    * Solution: authentication with private RSA key

# Attack Tree
![](https://github.com/AmyYang96/Nebulo-Client/blob/master/Attack%20Tree.png?raw=true)
                           
Figure 1: Attack Tree
