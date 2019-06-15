`$ systemctl start nginx`   run nginx web server

`$ systemctl stop nginx`   stop nginx web server

`$ cd /var/www/html`   go to the default directory which nginx server show

# Change root directory which nginx server show
`$ sudo vim /etc/nginx/sites-available/default`   Open the setting file

Change the following lone
`root /var/www/html;` => `root [your desired directory]`



