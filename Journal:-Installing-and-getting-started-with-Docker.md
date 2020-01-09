I installed docker from the following link: 
https://docs.docker.com/docker-for-mac/install/

This installed Docker Desktop on my local machine. However, I initially was unable to use docker on the command line. I discovered this was because the executable was located at /usr/local/bin/docker, and /usr/local/bin was not part of $PATH on my machine.  So, I added the following to my .bash_profile file:

`PATH="/usr/local/bin:${PATH}"
 export PATH`



