### Generate a key: 
```sh
gpg --gen-key
```
by default keys are stored in folder (directory):  ${HOME}/.gnupg/
### List (show) keys: 
```sh
gpg --list-public-keys
gpg --list-secret-keys
```
### Export a public key to file: 
```sh
gpg -ao publickey.asc --export user@host.com
```
**options**:

user@host.com : your email address (replace with actual email used in your key certificate)

--armor or -a : Create  ASCII  armored  output. The default is to create the binary

--output or -o + file name (here: 'publickey.asc') : Write output to file.  To write to stdout use - as the filename.
### Sign text from text file 
```sh
gpg --clear-sign somefile.txt
``` 
gpg will create a new file (like 'somefile.txt.asc') where signed text will be placed. 
### Import pulbic key: 
```sh
gpg --import publickey.asc
```
### Verify signature: 
```sh
gpg --verify somefile.txt.asc 
```

