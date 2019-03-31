### Generate a key: 
```sh
gpg --gen-key
```
by default keys are stored in ${HOME}/.gnupg/
### List (show) keys: 
```sh
gpg --list-public-keys
gpg --list-secret-keys
```
### Export a public key to file: 
```sh
gpg -ao publickey.asc --export user@host.com
```
user@host.com - your email address (replace with actual email used in your key certificate) 

