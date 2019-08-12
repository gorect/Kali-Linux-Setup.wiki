While an excellent source of information, the main Kali Linux page (https://docs.kali.org) can sometimes contain stale information.
At the time of writing, the documentation for rolling repositories (https://docs.kali.org/general-use/kali-linux-sources-list-repositories) has not been updated to reflect the 2019 update of Kali. 

By default, the sources.list file will look like this:

`cat /etc/apt/sources.list`

`#`


`...`

`deb http://http.kali.org/kali kali-rolling main non-free contrib`

`# deb-src http://http.kali.org/kali kali-rolling main non-free contrib`

`...`

To get access to the Source Repositories, which you will want in order to get source packages, uncomment the **"deb-src"** line in the config file.
However, this alone will not always work when running the apt update or apt upgrade commands, and could return a connection error or dns resolution error.

The simplest fix for this is to change the leading **"http://" to "https://"** in the **/etc/apt/sources.list** config file like so.

`deb https://http.kali.org/kali kali-rolling main non-free contrib`

`deb-src https://http.kali.org/kali kali-rolling main non-free contrib`

Then for this change to take, run

`apt-get update -y`

and Kali will refresh its cache and try to pull updates and upgrades from the updated sources.list file