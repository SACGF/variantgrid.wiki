You need to have completed [[Install]] and [[Install Python venv]] first - the services run out of the ```.venv``` in the VariantGrid install dir.

This describes how to install VariantGrid on a server using services, a way for Unix to run programs all the time (ie not by a user logged in on a shell)

## Settings ##

In your settings files, be sure to set ```DEBUG=False```. [See Django docs why to never deploy a site into production with DEBUG turned on](https://docs.djangoproject.com/en/stable/ref/settings/#std:setting-DEBUG)

### NGINX ###

You will need to modify /etc/nginx/nginx.conf to work as a proxy.

There is an example at `${VARIANTGRID_DIR}/config/nginx.conf` — it runs on port 80 and handles static
files. For HTTPS, get a certificate with [certbot](https://certbot.eff.org/) and let it add the SSL
server block and the http → https redirect for you.

```
cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf.ORIG
cp ${VARIANTGRID_DIR}/config/nginx.conf /etc/nginx/

```

Note that upload size limits are handled here via `client_max_body_size` (there is no Django-side
request/file size cap).

Edit the newly copied file, you need to change at least 3 lines: the IP address, and the path to the static files eg:

```
server {
    listen   80;
    server_name 130.56.244.155;   # <---------------------------------- ** Change IP **
    add_header Access-Control-Allow-Origin 130.56.244.155; # <--------- ** Change IP **

    location /static/{
    autoindex on;
    root /opt/variantgrid/variantgrid/sitestatic; # <------------------ ** Change Path **
    }
}
```

If you're on a VM with a small root partition, change where NGINX puts temp upload files (remember to assign this write permission to the nginx user - which is probably "www-data"):

```
client_body_temp_path /mnt/nginx_upload_temp;
```

For the changes to take effect you'll need to have nginx reload the config file (simply restarting nginx will not have the same effect).

```
sudo nginx -s reload
```

## Services ##

Create the dir for services to log to: 

```
sudo mkdir /var/log/variantgrid
sudo chown variantgrid /var/log/variantgrid
```

We use SystemD (every supported Ubuntu release uses it).

### Service /etc/variantgrid .env files 

Gunicorn and Celery rely on .env files to set various things. Copy the defaults into ```/etc/variantgrid```:

```
cd ${VARIANTGRID_DIR} # Wherever this is
sudo mkdir -p /etc/variantgrid
sudo cp -r config/celery config/gunicorn config/variantgrid.env /etc/variantgrid/
```

**```/etc/variantgrid/variantgrid.env``` is the one file you need to look at.** Every service reads it, and it holds a single setting - where VariantGrid is installed:

```
VG_INSTALL_DIR="/opt/variantgrid"
```

Set that to your install dir (eg ```/mnt/variantgrid```) and you're done - everything else is derived from it. The services ```cd``` there before starting, so the celery/gunicorn .env files can use paths relative to it, and run out of the ```.venv``` created by ```uv venv``` in [[Install Python venv]]:

```
# grep GUNICORN_BIN /etc/variantgrid/gunicorn/gunicorn.env
GUNICORN_BIN=".venv/bin/gunicorn"

# grep CELERY_BIN /etc/variantgrid/celery/*.env
CELERY_BIN=".venv/bin/celery"

# grep schedule /etc/variantgrid/celery/celeryd_beat.env
CELERYD_OPTS="--detach --schedule=data/celery_beat_schedule"
```

If you keep your Python environment somewhere else, put an absolute path in ```CELERY_BIN```/```GUNICORN_BIN``` instead.

**Upgrading from an older install:** these files used to hardcode ```/usr/local/bin``` and the install dir, so there were per-location copies (```celeryd_beat_opt.env```, and ```config/systemd/opt``` vs ```config/systemd/mnt```). Those are gone - re-copy the config as above, set ```VG_INSTALL_DIR```, delete any leftover ```/etc/variantgrid/celery/celeryd_beat_opt.env```, then re-install the service files (below) and ```sudo systemctl daemon-reload```.

### SystemD ###

The service files work for any install location - they get the path from ```VG_INSTALL_DIR``` set above - so install them as-is (see also ```config/systemd/README.txt```):

```
cd ${VARIANTGRID_DIR}/config/systemd
sudo cp *.service /lib/systemd/system
for i in *.service;
    do sudo systemctl enable $(basename ${i});
done;

# Then start them (the scripts call "service ... start" so need root)
sudo ${VARIANTGRID_DIR}/scripts/start_services.sh
```

If you have to change them once they've been installed, make sure to 
```
sudo systemctl daemon-reload
sudo ${VARIANTGRID_DIR}/scripts/restart_services.sh
```
for the changes to be picked up

The ```daemon-reload``` is for the ```.service``` files. The ```/etc/variantgrid``` .env files are read each time a service starts, so changing ```VG_INSTALL_DIR``` just needs ```sudo ${VARIANTGRID_DIR}/scripts/restart_services.sh```.

## Deploy ##

To create the static folders desired by nginx, you'll need to run Django's various collect statics.
This can be achieved with scripts/upgrade.sh (as the variantgrid user) - activate the venv first, as the
script just calls ```python3```:

```
sudo su variantgrid
cd ${VARIANTGRID_DIR}
source .venv/bin/activate
./scripts/upgrade.sh auto
```

## Mail Server ##

You can create users using the admin tool, or allow people to create their own accounts via the registration process, which requires an email server.

Instructions to [[Install Postfix]] (requires a domain name)

## Data Storage ##

A VM root partition is usually quite small, so we need to move data storage onto mounted disks

* [[Moving Redis/Postgres directories to different disks]]
