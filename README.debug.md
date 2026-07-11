Apache2 and PHP-FPM do not work. How to fix it?

At first we do need to know if Apache2 and PHP are on at all?
We run Apache2 server ( in my case: https://hub.docker.com/layers/library/httpd/2.4/images/sha256-facd7a9ef4225c56d531cc2d1c26a0576edf417fb6d49f2f1b279994a8387666 ), 
we log into it (in my case it is: `docker compose exec web bash` ) and we check it:

- `cat /etc/os-release` ,- tells us it’s Debian GNU/Linux 11(bullseye). In case we do want to do something in the OS level, we refer to this documentation: https://www.debian.org/doc/
`apt-get install procps`
