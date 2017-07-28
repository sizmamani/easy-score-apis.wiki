## Login by username and password

### Public 
### Post
    /api/login 
### Parameters 
    {
     secret_key: 'maleki',  (No token needed, secure by a dummy secret key like 'maleki')
     username : 'user@demo.com',
     password: '*******' (encrypted password)
    }
_for encrypt methods refer to CryptoJS_

### Response
    {
     name: "user user",
     mobile: "+6011",
     token: "jkskljhasklassxgfHGFHGFGHFHGGKHLKJKJHKJHKJHJKHGJFGHFDGFXDSREWSFXVKJLJOIUI&Y*^%&TFUYGFUR^%$ETDHV",
     tokenExpiry: "1537208160000",  (millisecond internal clock in javascript) 
     username: "user@demo.com",
     profilePicture: "Image.jpg",
     isActive: "false", (is user confirmed by email)
     lastLogin: "1537208150000",
     role: "1" or "2" or "3"   (normal user, expert, admin)  
    }



***

## Login by token
### Private
### Post
### URL
    api/token
### Parameters
    {
     token: "ssslksjlaskjkjsckldsjudshkuhuygt67576uygiuewhiey98e7329^&%^$%YTHJ"
    }

### Response
    {
     name: "user user",
     mobile: "+6011",
     token: "jkskljhasklassxgfHGFHGFGHFHGGKHLKJKJHKJHKJHJKHGJFGHFDGFXDSREWSFXVKJLJOIUI&Y*^%&TFUYGFUR^%$ETDHV",
     tokenExpiry: "1537208160000",  (millisecond internal clock in javascript) 
     username: "user@demo.com",
     profilePicture: "Image.jpg",
     isActive: "false", (is user confirmed by email)
     lastLogin: "1537208150000",
     role: "1" or "2" or "3"   (normal user, expert, admin)  
    }    