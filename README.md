# GW Docs
There are 2 sets of docs
- AP Docs: from TIP wlan-ucentral-schema https://github.com/Telecominfraproject/wlan-ucentral-schema
- Switch Docs: from TIP ols schema github.com/Telecominfraproject/ols-ucentral-schema

# Host
The host is: `test-b-gw.graphite.joindigital.com` or `23.238.9.3`

Which is on RackNerd `Join-LA-VM2`

The sites are live at these two locations.

- [gw-sw-docs](https://gw-sw-docs.graphite.joindigital.com/ucentral-schema.html)
- [gw-ap-docs](https://gw-ap-docs.graphite.joindigital.com/ucentral-schema.html)

# Caddy
Since test-b is an openwifi instance it already has caddy.

The only change was an external docker network create.

`docker network create openwifi`

and a modification to the original docker-compose.yml file inside the `~/sdk-deploy/env-test-b/` direcotry.

```yml
# This is the Join def deployment file for thee SDK
volumes:
  kafka_data:
    driver: local
  postgresql_data:
    driver: local

networks:
  openwifi:
    external: true
```
Example `Caddyfile` is in this repo.

# How it is deployed
Must set up Caddy as described above and create docker network `openwifi` before this step

Created new directory in `~/docker/gw-docs`

```bash
admin@Join-LA-VM2:~/docker/gw-docs$ ls -al
total 20
drwxrwxr-x 4 admin admin 4096 Jun 11 23:53 .
drwxrwxr-x 3 admin admin 4096 Jun 11 23:12 ..
drwxrwxr-x 2 admin admin 4096 Jun 11 23:54 build-ap
drwxrwxr-x 2 admin admin 4096 Jun 11 23:54 build-sw
-rw-rw-r-- 1 admin admin 2955 Jun 11 23:53 docker-compose.yml
```

Then simply

```bash
docker compose up -d
```

Make sure DNS records are up to date

# Useful Commands
```bash
docker exec caddy caddy reload --config /etc/caddy/Caddyfile

```
