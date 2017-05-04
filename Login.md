The client will upload the signed certificate that it received from the server to log in, in addition to the password of the RSA private key. The server will get the user’s profile. If there exists a profile, a key fingerprint will be generated. The key fingerprint represents the private key. The user will be logged in.

![](https://raw.githubusercontent.com/AmyYang96/Nebulo-Client/beea0fdd7a1c587bdbbdf0f5906f49fca8337fe8/login%20diagram.png)

Figure: Login communication between client and server

## Use Case Table
|   | “Login” Use Case |
| -- | ---------------------- |
| Use Case Name | Log |
| Use Case Description | Client logs in to chat |
| Primary Actor | Client, Server |
| Pre-conditions | The desktop app is running. <br/>User has a signed certificate|
| Trigger | User needs to log in |
| Basic Flow | 1. Client uploads certificate<br/>2. Get user profile <br/> 3. Server generates user’s key fingerprint |
| Post-Conditions | Client gets logged in |
| Alternate Flows | Client is not looged in |
| Priority | Essential, must be implemented |

