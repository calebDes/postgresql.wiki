
1.) Went to: _https://hub.docker.com/_/postgres_ pulled the image and downloaded it 
2.) run this comand:`$ docker run --name some-postgres -e POSTGRES_PASSWORD=mysecretpassword -d postgres` to start up a postgres instance
3.) vi docker-compose.yml example:
`_version: '3.1'_`

`_services:_`

  `_db:_`
    `_image: postgres_`
    `_restart: always_`
    `_environment:_`
      `_POSTGRES_USER: example_`
      `_POSTGRES_PASSWORD: example_`
    `_ports:_`
      `_- 5439:5439_`
    

  `_adminer:_`
    `_image: adminer_`
    `_restart: always_`
    `_ports:_`
      `_- 8080:8080_`

(make sure that u add those ports to the fire wall then reload it after)
4.)docker-compose up -d 
5.)update postgresql.conf file `vi /etc/postgresql/12/main/postgresql.conf` go to where it says listen on and make sure its '*' and that the port is 5432
update pg_hba.conf file `vi /etc/postgresql/12/main/pg_hba.conf` add new host all all 0.0.0.0/0 in ipv4 and ipv6 and restart postgres
6.) add user to postgres `su - postgresql` then `psql` then `CREATE ROLE username LOGIN SUPERUSER PASSWORD password;` su - back to your host
7.)docker compose up and search http://host_name:8080 and change to postgresql, then ad server which is going to be host_name:5432, then username, then password and then you should be able to get in 



