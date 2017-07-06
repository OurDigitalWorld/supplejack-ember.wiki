For our demonstration, and to further our own understanding of Supplejack, we built an instance of Supplejack-Docker in DigitalOcean. The process would likely be very similar for AWS EC2 (or another provider) 

### Architect it! ###

We utilized a two "droplet" (server) system for our project. One droplet acts as file host [SJ1], allowing multi-users access to the files like `record_schema.rb`, that would be regularly edited by multiple developers. The second droplet [SJ2] acts as the docker host (playing the role that Virtualbox does in the local deployment of Supplejack-Docker)

These droplets have the following specs:
- SJ1 8GB/80GB Ubuntu LEMP
- SJ2 8GB/80GB Ubuntu LEMP      

### Build it! ###

[Build and secure](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-16-04) an SJ1 server for yourself. Build only one server at this time. You can select the LEMP one-click app here to reduce your workload.

Follow until **Step 4** in [Supplejack-Docker in Linux](https://github.com/OurDigitalWorld/supplejack-ember/wiki/Supplejack-Docker-in-Linux). (We cloned the Supplejack-Docker repository into the home folder of a shared admin user account). This time after you move to the directory . . . 

`$ cd supplejack_docker`

generate a DigitalOcean access token and create the new server by using the DigitalOcean driver instead of the VirtualBox one [you could use the AWS driver one too if that's how you roll]. Here's a list of [drivers](https://docs.docker.com/machine/drivers/)


```
docker-machine create --driver digitalocean --digitalocean-access-token=YOUR-ACCESS-TOKEN-HERE --digitalocean-size 8gb supplejack-docker
```

This will spin up a new droplet [SJ2] for you! Once that's done, secure it like you did for SJ1 and install the remaining [LEMP](https://www.digitalocean.com/community/tutorials/how-to-install-linux-nginx-mysql-php-lemp-stack-in-ubuntu-16-04) pieces. 





- How much does this cost?
- UFW ports allow 
- NGINX congif (digital ocean - copy)
- access SJ2 - docker - 
- port in ip 



