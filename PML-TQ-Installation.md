I will assume some basic knowledge of Bash and Perl. I also assume using root account (prefix commands with `sudo` when required)

## 1. Installing PostgreSQL

Use guide here: http://www.postgresql.org/download/linux/ubuntu/

```.bash
apt-get install postgresql postgresql-client postgresql-contrib postgresql-server-dev
```

You will have to install _dev_ package for server in order to successfully compile CPAN modules later.

## 1.1. Creating pmltq user

Use guide here: http://www.cyberciti.biz/faq/howto-add-postgresql-user-account/
or follow:
```.bash
su - postgres
psql template1
```
```.sql
CREATE USER pmltq WITH PASSWORD '*your_password*';
CREATE DATABASE pmltq;
GRANT ALL PRIVILEGES ON DATABASE pmltq to pmltq;
ALTER USER pmltq CREATEDB;
```

## 2. Installing TrEd

We will need Subversion.

```
apt-get install subversion
```

I'll assume installation to `/opt`

```.bash
mkdir -p /opt/tred
cd /opt/tred
```

Install header files needed for future compilation.
```
apt-get install libx11-dev libxft-dev libfontconfig1-dev libpng12-dev
cpan IO::Zlib
```

Install using installation script
```
wget http://ufal.mff.cuni.cz/~pajas/tred/install_tred.bash
bash install_tred.bash --tred-dir /opt/tred --system /usr/bin/start_tred

rm install_tred.bash
```

Install virtual framebuffer for print service to work.

```
apt-get install xvfb
```
