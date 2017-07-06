WIP

To act as a discovery layer for our Supplejack-Docker in the cloud instance we built an Ember Client in the cloud. 

This too, is a DigitalOcean droplet with the following specs:
- SJ3 8GB/80GB Ubuntu LEMP

**If your running the application without `fastboot`**

On a local version of your client (see the [Ember Client](https://github.com/OurDigitalWorld/supplejack-ember/wiki/Ember-client) page), make sure you change the following variables in `environment.js`

```
    ENV.APP.host = 'http://SJ1-IP-ADDRESS:3000';
    ENV.APP.namespace = '';
    ENV.APP.api_key = 'YOUR-API-KEY';
```

Then run
`$ ember build`

and load the `dist` folder onto you web server with `scp`, `rsync` or even `ftp`.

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

**If you're running the application with `fastboot`, you can again build it locally.**

Ember Client in the cloud WIP

   - scp
   - fastboot PORT=8000 node fastboot-server.js
   - package.json
   - multiple client s- triclops

