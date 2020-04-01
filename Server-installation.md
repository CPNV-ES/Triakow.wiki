# Installation on Debian 9

- IP address: 34.248.72.226
- Domain name: react.actualit.info

## Dependencies

```bash
    # Update packages
    sudo apt update
    # Install Nginx
    sudo apt install nginx
    # Install Git
    sudo apt install git
    # Verify Nginx is running
    sudo systemctl status nginx
    # Install NodeJS and NPM
    curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -
    sudo apt install build-essential nodejs
    # Verify they've been installed
    node --version
    npm --version
```

## Nginx

### Apache vs Nginx

Nginx is way faster to serve static files. It is also the market leader for web servers.

If you wish to read more, there are many good articles that you can read:
- [Nginx' Wikipedia page](https://en.wikipedia.org/wiki/Nginx)
- [Apache vs Nginx: Practical Considerations, from DigitalOcean](https://www.digitalocean.com/community/tutorials/apache-vs-nginx-practical-considerations)
- [Apache Vs NGINX – Which Is The Best Web Server for You?, from ServerGuy](https://serverguy.com/comparison/apache-vs-nginx/)

### Configuration

```bash
    # Create a folder for the project
    sudo mkdir /var/www/trivago
    # Assign the directory to the current user (admin)
    sudo chown -R admin:admin /var/www/trivago
    # Create a sample page in order to test if the configuration is working
    echo "<h1>Hello, world Welcome to Trivago</h1>" > /var/www/trivago/index.html
```

Then, open Vim or Nano and write the following configuration in */etc/nginx/sites-available/trivago.conf* :
```conf
server {
	listen 80;
	listen [::]:80;

	server_name react.actualit.info;
	root /var/www/Triakow/build;

        index index.html;

	# index.html fallback
	location / {
		try_files $uri $uri/ /index.html;
	}

	location /locales/ {
                autoindex on;
        }


}
```

```bash
    # Remove the default website from the enabled site in order to avoid collision
    sudo rm /etc/nginx/sites-enabled/default
    # Enable the site
    sudo ln -s /etc/nginx/sites-available/trivago.conf /etc/nginx/sites-enabled
    # Restart Nginx to apply changes
    sudo systemctl restart nginx
```

### Does it work?

Open a web browser on another machine and type the IP address of the machine. If you see what you wrote in the HTML file before, everything is working. Do the same again, but with the domain name this time.

## Sources

- [Nginx configuration file](https://www.digitalocean.com/community/tools/nginx#?0.domain=react.actualit.info&0.path=%2Fvar%2Fwww%2Ftrivago&0.document_root=&0.ipv4=&0.https=false&0.php=false&0.fallback_html)