# CasaOS Redis App

Redis in-memory data store as a CasaOS-compatible app.

## Install

In CasaOS Web UI → Add Custom Install URL:
```
https://raw.githubusercontent.com/funkman733/casaos-redis-app/main/Apps/Redis/docker-compose.yml
```

Or register this repo as additional App Store in CasaOS (Settings → App Store).

## Usage

Connect from other containers on `redis_default` network:
```
host: redis
port: 6379
```

For shared use (e.g. Nextcloud cache), connect Redis container to the network of the consuming app:
```bash
docker network connect <other_app_default> redis
```

## Author

GiaNetMedia (funkman733)
