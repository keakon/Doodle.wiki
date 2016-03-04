## 构建镜像

```bash
$ cd doodle/docker
$ docker build -t keakon/doodle .
```

## 部署并运行镜像

```bash
$ docker network create doodle
$ docker run -d --name redis --net doodle redis
$ docker run -d --name doodle --net doodle -p 8080:8080 --env REDIS_HOST=redis keakon/doodle
```