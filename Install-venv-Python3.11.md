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

It's possible (bgzip installs now)[https://github.com/xbrianh/xbgzip/issues/9?notification_referrer_id=NT_kwDOAAulQbIxMTMwMzk1NjkyOTo3NjMyMDE&notifications_query=is%3Aunread#issuecomment-2198757480

otherwise do the [workaround for bgzip](https://github.com/xbrianh/xbgzip)

```
python3.11 -m pip install --upgrade cython
cd /tmp
git clone https://github.com/xbrianh/xbgzip
cd xbgzip
make bgzip_utils.c
python3.11 -m pip install .
```

```
python3 -m pip install psycopg2-binary
python3 -m pip install ipython # for nice shell
python3.11 -m pip install -r requirements-dev.txt
```

I then did some changes to services in https://github.com/SACGF/variantgrid/issues/924 so I could make the services load the python3.11 stuff