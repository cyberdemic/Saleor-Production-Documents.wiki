# Overview
This guide details instructions on how to build Saleor for production using Docker Swarm on a 3-node cluster using Ubuntu(18.04) hosted on DigitalOcean. 

# Requirements
* [DigitalOcean](https://www.digitalocean.com) account
* [Docker Hub](https://hub.docker.com/) account
* A domain name
* Docker / Docker Machine

# Setup

1. Optional: To host media and static files on DigitalOcean: create 2 DigitalOcean spaces, one for media and one for static files. Then create a Spaces API key and secret. Keep note of your bucket names, the region they were created in, and your API key/secret. ([Tutorial](https://www.digitalocean.com/community/tutorials/how-to-create-a-digitalocean-space-and-api-key))
    * If you have an existing saleor `media/` folder upload its contents to your `media-bucket` that was just created.

2. Create a new PostgreSQL(version 11) database on DigitalOcean. ([Tutorial](https://www.digitalocean.com/docs/databases/postgresql/how-to/create/))
    * Once created: go to tab “Users & Databases” create a new user “saleor”.
    * On the "Overview" tab, take note of the connection parameter url starting with `postgres://` as this will be what is used for the `DATABASE_URL` variable inside the stack file.
    * If you have an existing database, you can import it. ([Tutorial](https://www.digitalocean.com/docs/databases/postgresql/how-to/import-databases/))

3. Set up an SSH key that will be used to create the servers as well as access and manage them. ([Tutorial](https://www.digitalocean.com/community/tutorials/how-to-configure-ssh-key-based-authentication-on-a-linux-server))

4. Create an API key (read/write) that will be used for creating the servers. ([Tutorial](https://www.digitalocean.com/docs/apis-clis/api/create-personal-access-token/))
    * Note the API key as that will be used later. 

5. Start SSH agent with SSH key created above.
    * `eval $(ssh-agent -s)`
    * `ssh-add ~/.ssh/private_key_name`

6. Export the required environment variables for creating the servers. More info on DigitalOcean region and size can be found [here](https://developers.digitalocean.com/documentation/v2/#create-a-new-droplet).
    * DO_TOKEN - Use API key from above step
    * DO_SIZE - (e.g. s-2vcpu-4gb)
    * DO_REGION - (e.g. sfo3)
    * SSH_FINGERPRINT - (e.g. 8d:30:8a...)
        * Use the format of "8d:30:8a..." with a command like `ssh-keygen -E md5 -lf  ~/.ssh/id_rsa.pub`.
        * Make sure to use same key that you created above.

7. Clone or fork [Saleor Platform](https://github.com/mirumee/saleor-platform) repo and modify or add the following files:
    * ADD [setup-servers.sh](https://github.com/cyberdemic/Saleor-Production-Documents/blob/master/setup-servers.sh)
        * Script explained in step 7
    * ADD [daemon.json](https://github.com/cyberdemic/Saleor-Production-Documents/blob/master/daemon.json)
        * For additional security
    * ADD [redis.conf](https://github.com/cyberdemic/Saleor-Production-Documents/blob/master/redis.conf)
        * Adds encryption to redis. Make sure to change `requirepass`.
    * ADD [stack-saleor.yml](https://github.com/cyberdemic/Saleor-Production-Documents/blob/master/stack-saleor.yml) and MODIFY:
        * CELERY_BROKER_URL: Change password to match `requirepass` in [redis.conf](https://github.com/cyberdemic/Saleor-Production-Documents/blob/master/redis.conf)
        * AWS_MEDIA_BUCKET_NAME: `media-bucket-name`
        * AWS_STORAGE_BUCKET_NAME: `static-bucket-name`
        * AWS_S3_REGION_NAME: `region-name` (e.g. sfo3)
        * AWS_S3_ENDPOINT_URL: `https://region-name.digitaloceanspaces.com`
        * AWS_ACCESS_KEY_ID: `spaces-access-key`
        * AWS_SECRET_ACCESS_KEY: `spaces-secret-access-key`
    * ADD [stack-proxy.yml](https://github.com/cyberdemic/Saleor-Production-Documents/blob/master/stack-proxy.yml)
    * MODIFY **saleor/Dockerfile** [file](https://github.com/cyberdemic/Saleor-Production-Documents/blob/master/Dockerfile.saleorcore)
        * Change `ALLOWED_CLIENT_HOSTS` to match your domain
    * MODIFY **saleor-storefront/Dockerfile** [file](https://github.com/cyberdemic/Saleor-Production-Documents/blob/master/Dockerfile.storefront)
        * Change `API_URI` to your domain name
    * MODIFY **saleor-dashboard/Dockerfile** [file](https://github.com/cyberdemic/Saleor-Production-Documents/blob/master/Dockerfile.dashboard)
        * Change `API_URI` to your domain name and note the dashboard is mounted to `/admin/`
    * MODIFY **saleor-storefront/nginx/default.conf** [file](https://github.com/cyberdemic/Saleor-Production-Documents/blob/master/storefront-default.conf)
        * Change `server_name` to your domain name
    * MODIFY **saleor-dashboard/nginx/default.conf** [file](https://github.com/cyberdemic/Saleor-Production-Documents/blob/master/dashboard-default.conf)
        * Change `server_name` to your domain name
    * MODIFY **saleor/saleor/settings.py**
        * `DEBUG = False`
        * INTERNAL_IPS
        * MIDDLEWARE add the following middlewares to the list for security:
            * `"django.middleware.csrf.CsrfViewMiddleware"`
            * `"django.middleware.clickjacking.XFrameOptionsMiddleware"`
        * `ENABLE_SSL = True`
        * Inside `if ENABLE_SSL` block add: `CSRF_COOKIE_SECURE = True`
        * `ALLOWED_HOSTS` - add your domain name
        * Below `SECURE_PROXY_SSL_HEADER` add 2 more variables for security:
            * `SECURE_BROWSER_XSS_FILTER = True`
            * `SECURE_CONTENT_TYPE_NOSNIFF = True`

8. Build Docker images and push to Docker Hub
    * Build and push Saleor Api:
        * `docker build -t docker_hub_name/api_image_name saleor/`
        * `docker image push docker_hub_name/api_image_name`
    * Build and push Saleor Storefront:
        * `docker build -t docker_hub_name/storefront_image_name saleor-storefront/`
        * `docker image push docker_hub_name/storefront_image_name`
    * Build and push Saleor Dashboard:
        * `docker build -t docker-hub_name/dashboard_image_name saleor-dashboard/`
        * `docker image push docker_hub_name/dashboard_image_name`
    * Make sure to change [stack-saleor.yml](https://github.com/cyberdemic/Saleor-Production-Documents/blob/master/stack-saleor.yml) image names to match your Docker Hub id and image name. 
    * Note: `api` and `worker` service both share the same image. (e.g. `docker_hub_name/api_image_name`)

9. Run the [setup script](https://github.com/cyberdemic/Saleor-Production-Documents/blob/master/setup-servers.sh) that does the following:
    * Create the servers using the above variables. If the server names exist in docker-machine, prompt to remove them. 
    * Update and configure servers for Saleor, install DigitalOcean monitoring agent, and install and enable [GlusterFS](https://www.gluster.org/) for persistent storage(used for volume data).
    * Add persistent storage volumes with GlusterFS located in `/gluster/volume1/` directory of each server.
        * Anything created in `/mnt` directory of the Master Node($do_manager) gets replicated across all nodes.
        * `/gluster/volume1/saleor-redis/` - used for Redis data
        * `/gluster/volume1/traefik-public-certificates/` - stores proxy certificate data
        * **TODO: Is it only master node or any node /mnt?**
    * Create Docker Swarm with 3-nodes; all managers:
        * ddvc1(Master node), ddvc2, ddvc3
            * Server names can be changed in the script
10. If the script successfully completes, you will now have 3 running servers on DigitalOcean that are completely setup and ready to start deployment. Copy and paste the command to configure your shell for the Swarm Manager `ddvc1`. Docker commands that you run will now be run on your manager server from DigitalOcean.
    * Useful commands:
        * `docker-machine ls` - list your newly created servers (shows IP addresses)
        * `docker stack ps stack_name` - list tasks in the stack (useful for debugging with `--no-trunc`)
        * `docker service ls` - list services deployed
        * `docker service ps service_name` - get info on particular service (useful for debugging with `--no-trunc`)
        * `docker node ls` - shows nodes in your swarm
        * `docker service service_name` - get logs for different services

# Deploy

1. Setup and Deploy Proxy Stack
    * Export variables required by [stack-proxy.yml](https://github.com/cyberdemic/Saleor-Production-Documents/blob/master/stack-proxy.yml)
        * `EMAIL` - Email used to create certificate
        * `USERNAME` - Username to log into Traefik dashboard
        * `HASHED_PASSWORD` - Hashed password to log into Traefik dashboard
            * Create variable `PASSWORD` and run `openssl passwd -apr1 $PASSWORD` to get hashed password
            * Then `unset PASSWORD`
    * Deploy the stack:
        * `docker stack deploy -c stack-proxy.yml proxy`
2. Setup and Deploy Saleor
    * Export variables required by [stack-saleor.yml](https://github.com/cyberdemic/Saleor-Production-Documents/blob/master/stack-saleor.yml)
        * `DO_DB_USER` - set to "doadmin" **TODO: WHAT ABOUT SALEOR USER?**
        * `DO_DB_PASSWORD=<db_password>`
        * `GMAIL_USERNAME`
        * `GMAIL_PASSWORD`
    * Create secret key (keep secret and safe)
        * `echo "<secret_key>" | docker secret create secret_key -`
    * Make sure valid Docker Hub credentials: `docker login`
    * Deploy the stack: `docker stack deploy -c stack-saleor.yml saleor`
        * Add `--with-registry-auth` if using a private repo

