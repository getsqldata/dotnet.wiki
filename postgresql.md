# install

sudo apt install postgresql postgresql-contrib
sudo systemctl start postgresql.service
sudo apt-get -y install nedit
sudo -u user_name psql db_name
sudo -u postgres psql postgres
ALTER USER postgres WITH PASSWORD '1';
sudo service postgresql restart

postgresql.conf
listen_addresses = '*'
pg_hba.conf

host    all             all              0.0.0.0/0                       md5
host    all             all              ::/0                            md5
netstat -nlp | grep 5432
SHOW data_directory;


sudo apt install net-tools

file_fdw
pg_read_server_files

sudo usermod -a -G sudo pg_read_server_files