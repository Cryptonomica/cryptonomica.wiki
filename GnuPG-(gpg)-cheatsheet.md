
[GnuPG](https://en.wikipedia.org/wiki/GNU_Privacy_Guard) is a free and open sourced implementations of [OpenPGP standard](https://tools.ietf.org/html/rfc4880). 

If you have a UNIX system ([macOS](https://en.wikipedia.org/wiki/MacOS) or [Linux](https://en.wikipedia.org/wiki/Linux)) you probably already have [gpg](https://www.gnupg.org/documentation/manuals/gnupg/) (or gpg2) command available in command line (console).

For Windows see: []() or/and [Practical Introduction to GNU Privacy Guard in Windows](https://www.glump.net/howto/cryptography/practical-introduction-to-gnu-privacy-guard-in-windows) by [Brendan Kidwell](https://www.glump.net/about)

### Check if you have gpg (GnuPG) installed in your system: 

```sh
gpg --version
```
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
### Import pulbic key: 
```sh
gpg --import publickey.asc
```
### Sign text from text file 
```sh
gpg --clear-sign somefile.txt
``` 
gpg will create a new file (like 'somefile.txt.asc') where signed text will be placed. 
### Verify signature: 
```sh
gpg --verify somefile.txt.asc 
```

