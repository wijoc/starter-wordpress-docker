# Docker Compose Starter for wordpress

Dockerized wordpress starter using image:

- php-fpm
- wordpress
- mysql
- phpmyadmin

This is for personal development usage, and not recommended for production

---

## 🧰 Requirements

- Docker & Docker Compose

---

## 🚧 Installation

1. Clone or download the starter:

```bash
git clone git@github.com:starter-wordpress-docker.git
```

2. Move it into your WordPress project:

```bash
mv starter-wordpress-docker/* ./your-project-dir/
```

3. Open you project and adjust your compose with your text editor:

```bash
cd ./your-project-dir
nano ./docker-compose.development.yaml
```

or

```bash
vi ./docker-compose.development.yaml
```

4. Run compose.

```bash
docker compose -f ./docker-compose.development.yaml
```

x. Extra command you need to remember:

```bash
# Remove container
docker compose -f ./docker-compose.development.yaml down -v

# List container
docker ps -a

# Stop then remove all container
docker stop $(docker ps -qa)
docker rm $(docker ps -qa)

# restart all container
docker restart $(docker ps -qa)
```
