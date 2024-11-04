## Setting up Apache

### Steps
* Install httpd service on Linux Box
* Enable ports 80 and 443
 
```firewall-cmd --add-port=80/tcp --permanent```

```firewall-cmd --add-port=443/tcp --permanent```

* Delete default page in base httpd directory, and create index.html in /var/www/html
* add your own html code and you are done, you have a working local web server :)

## Takeaways

* I like apache
* But Nginx is better