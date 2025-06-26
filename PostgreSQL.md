# Install PostgreSQL on WSL2
1. Open WSL terminal.
2. Update Ubuntu packages: $sudo apt update.
3. Install PostgreSQL with: $sudo apt install postgresql postgresql-contrib
4. Confirm: $psql --version
5. Edit /etc/postgresql/15/main/postgresql.conf. user command to find the path -> $ sudo -u postgres psql -c 'SHOW config_file'
6. Uncomment listen_address and change it to listen_address = '*'
7. Login to psql as postgres default user. $sudo -u postgres psql. Provide sudo user password if asked.
8. ****postgres=#**** ALTER USER postgres WITH PASSWORD 'postgres'; 
it will return ALTER ROLE
9. Type \q next to postgres prompt. **postgres=#** \q
10. Install pgAdmin 4 on Windows 10/11.
11. Under Servers, right click and select Register->Server.
12. Under General -> Name = "WSL2 PostgreSQL".
13. Under Connection -> Host Name -> 127.0.0.1, Keep all default and password -> postgres. Click save.
14. Connection should be successful.
