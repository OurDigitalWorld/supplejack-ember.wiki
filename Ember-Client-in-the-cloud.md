WIP

To act as a discovery layer for our Supplejack-Docker in the cloud instance we built an Ember Client in the cloud. 

This too, is a DigitalOcean droplet with the following specs:
- SJ3 8GB/80GB Ubuntu LEMP

Once you have built your Ember client locally, (see the [Ember Client](https://github.com/OurDigitalWorld/supplejack-ember/wiki/Ember-client) page) load the folder onto you web server. 
If you don't intend to run it with `fastboot` you just run 

`ember build`

and then use `scp`, `rsync` or even `ftp` to put your `dist` folder on your server. 

Assuming you're using nginx on your server, modify your nginx config file:

```
        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
        #       try_files $uri $uri/ /index.html;
                proxy_pass http://127.0.0.1:8000/;
                   proxy_set_header Host $host;
                   proxy_set_header X-Real-IP $remote_addr;
                   proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                # Uncomment to enable naxsi on this location
                # include /etc/nginx/naxsi.rules
        }
```



Ember Client in the cloud WIP

   - scp
   - fastboot PORT=8000 node fastboot-server.js
   - package.json
   - multiple client s- triclops

