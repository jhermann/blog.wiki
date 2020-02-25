## Links
* https://forums.fast.ai/c/fastai-users/nbdev/48

## How-Tos
### Create Deploy Key on the Command Line

```sh
# Generate password-less private RSA key
openssl genrsa -out fastpages-blog.pem 4096

# Export public RSA key
openssl rsa -in fastpages-blog.pem -outform PEM -pubout -out fastpages-blog.pub

# Print in OpenSSH public key format
ssh-keygen -i -m PKCS8 -f fastpages-blog.pub 
```