# Install Ubuntu 22

```
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt-get update
sudo apt-get install python3.11 python3.11-dev python3.11-venv
```

Install virtual env

```
cd /opt/variantgrid  # Or wherever your install is
python3.11 -m venv env # This is recommended place - I added to .gitignore
source env/bin/activate
```

Seems to work best if you do this first:

```
python3.11 -m pip install --upgrade cython
```

```
python3 -m pip install psycopg2-binary
python3 -m pip install ipython # for nice shell
python3.11 -m pip install -r requirements-dev.txt
```

I then did some changes to services in https://github.com/SACGF/variantgrid/issues/924 so I could make the services load the python3.11 stuff