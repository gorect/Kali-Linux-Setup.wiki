If you get a GPG Keys have Expired Error Message and running the gpgKeyFixer.sh did not resolve the issue then you can try pulling the main Kali Keyring . deb file down and try installing it

_Depending on when you read this there might be a newer version available at "https://http.kali.org/pool/main/k/kali-archive-keyring/" just look for an "all.deb" file for whatever year.version is newest.(At the time of writing, the newest version is included in the comman below.)_


First run:

`wget https://http.kali.org/kali/pool/main/k/kali-archive-keyring/kali-archive-keyring_2018.2_all.deb`

After the wget has finished pulling down the .deb file you will then need to install the package with the dpkg command.
Use the dpkg command and the -i flag to install the package, like so:

`dpkg -i kali-archive-keyring_2018.2_all.deb`

And now rerun

`apt update && apt upgrade`

Hopefully that fixes your issue with upgrading Kali 2019