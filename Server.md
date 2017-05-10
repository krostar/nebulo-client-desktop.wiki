The server is a HTTPS server that is a RESTful web server. It has a database that will store user profiles and messages as JSON objects. The server will also sign and issue certificates to users to log in. On SSL Labs, the SSL Report gave our server a grade of A+ in the beginning. However, when we implemented the issuing of certificates, the grade was dropped to B because the "[server's certificate chain is incomplete](https://www.ssllabs.com/ssltest/analyze.html?d=api.nebulo.io&latest)" although every category had a score of 100. The server is on a different [repository](https://github.com/krostar/nebulo-server). 

## User
The following code snippet is the structure that contains the attributes of a user.

    type User struct {
        ID           int       `json:"-" gorm:"column:id; primary_key; not null"`
        PublicKeyDER []byte    `json:"-" gorm:"column:key_public_der; size:2000; not null"`
        FingerPrint  string    `json:"key_fingerprint" gorm:"column:key_fingerprint; size:51; not null"`
        DisplayName  string    `json:"display_name" gorm:"column:display_name; size:42" validator-update:"string=length:max|42"`
        Signup       time.Time `json:"signup" gorm:"column:signup; not null" sql:"DEFAULT:current_timestamp"`
        LoginFirst   time.Time `json:"login_first" gorm:"column:login_first; not null" sql:"DEFAULT:'1970-01-01 00:00:00'"`
        LoginLast    time.Time `json:"login_last" gorm:"column:login_last; not null" sql:"DEFAULT:'1970-01-01 00:00:00'"`n
    }

### Create User
When creating a new user, the server will need to sign a certificate to send to the user. Then, it will derive a public key from the signed certificate and save it in the user profile, along with the fingerprint of the key.

### Sign Certificate
The signed certificate is based on the client's certificate request that was created with the client's private key.

![](https://raw.githubusercontent.com/AmyYang96/Nebulo-Client/13edde7c847ba4880aa4e9640758a38817afe7e0/sign%20certificate.png)

### Update User 
The user can also edit the user name.


## Routers
The server also configures TLS for routers.
