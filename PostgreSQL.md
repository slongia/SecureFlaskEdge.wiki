# Install PostgreSQL on WSL2
1. Open WSL terminal.
2. Update Ubuntu packages: $sudo apt update.
3. Install PostgreSQL with: $sudo apt install postgresql postgresql-contrib
4. Confirm: $psql --version
5. Login to psql as postgres default user. $sudo -u postgres psql. Provide sudo user password if asked.
6. ****postgres=#**** ALTER USER postgres WITH PASSWORD 'postgres'; 
it will return ALTER ROLE
7. Type \q next to postgres prompt. **postgres=#** \q
8. Install pgAdmin 4 on Windows 10/11.
9. Under Servers, right click and select Register->Server.
10. Under General -> Name = "WSL2 PostgreSQL".
11. Under Connection -> Host Name -> 127.0.0.1, Keep all default and password -> postgres. Click save.
