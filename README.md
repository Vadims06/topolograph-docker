# topolograph-docker
## Quickstart
Install Docker with Docker Compose v2 (on Windows and macOS: Docker Desktop).

The Topolograph image comes under the [Topolograph Suite licence](https://topolograph.com/legal); read it before you install.

```bash
git clone https://github.com/Vadims06/topolograph-docker.git
cd topolograph-docker
cp env.example .env
docker compose pull
```

The image is signed: [check the signature](#check-the-signature), then start it:

```bash
docker compose up -d
```

Or run the `install.sh` script. It also creates the keys of the server and shows how to add a watcher:

```bash
curl -O https://raw.githubusercontent.com/Vadims06/topolograph-docker/master/install.sh
chmod +x install.sh
sudo ./install.sh
```

The Topolograph site will be available after a few minutes.
Open the URL `http://localhost:8080/` in a web-browser.

## Upgrading MongoDB
Since December 2026 `docker-compose.yml` runs MongoDB 8.0 and pins the Topolograph image to a tag, so `git pull` moves the image and MongoDB together.

An install created before that runs MongoDB 4.2 with the image tag `latest`. Topolograph 3 needs MongoDB 8.0: once it is published as `latest`, such an install no longer starts after `docker compose pull`. Upgrade MongoDB before that. To stay on Topolograph 2 for now, keep the files of that version: `git checkout d285f22` instead of `git pull`.

First check the CPU:

```bash
grep -m1 -o avx /proc/cpuinfo
```

**Output `avx`: move to MongoDB 8.0.** MongoDB 8.0 cannot open data files written by 4.2: started on them, the `mongodb` container stops with `UPGRADE PROBLEM` and the data stays untouched. Move the data with a dump and a restore:

```bash
# 1. with the old docker-compose.yml (mongo:4.2), dump the Topolograph data
docker compose up -d mongodb
docker compose exec -T mongodb sh -c 'mongodump --archive --gzip -u "$MONGO_INITDB_ROOT_USERNAME" -p "$MONGO_INITDB_ROOT_PASSWORD" --authenticationDatabase admin --db "$MONGO_INITDB_DATABASE" --excludeCollection system.users --excludeCollection system.version' > topolograph-mongo42.archive.gz
ls -lh topolograph-mongo42.archive.gz   # must not be empty; keep it until step 4 succeeds
# 2. remove the old data volume
docker compose down
docker volume ls | grep mongodbdata
docker volume rm <the volume listed above>
# 3. take the new docker-compose.yml and start MongoDB 8.0 with an empty volume
git pull
docker compose up -d mongodb
# 4. restore, then start everything
docker compose exec -T mongodb sh -c 'mongorestore --archive --gzip -u "$MONGO_INITDB_ROOT_USERNAME" -p "$MONGO_INITDB_ROOT_PASSWORD" --authenticationDatabase admin' < topolograph-mongo42.archive.gz
docker compose up -d
```

To go back, check out the previous `docker-compose.yml`, remove the volume again and restore the same archive into MongoDB 4.2.

**No output: stay on Topolograph 2 with MongoDB 4.4.** MongoDB 5.0 and later do not start on a CPU without AVX, so Topolograph 3 needs a host whose CPU has it. MongoDB 4.4 opens the 4.2 data in place. Take a dump first (step 1 above) and keep it, then take the last files for Topolograph 2, not `git pull`:

```bash
git fetch
git checkout d285f22
cat > docker-compose.override.yml <<'YAML'
services:
  mongodb:
    image: mongo:4.4
  flask:
    image: vadims06/topolograph:2.73.4
  flask-socketio:
    image: vadims06/topolograph:2.73.4
  flask-create-creds-from-env:
    image: vadims06/topolograph:2.73.4
YAML
docker compose pull
docker compose up -d --build
```

MongoDB 4.4 no longer gets security fixes: move the install to a host whose CPU has AVX when you can. Dump the data as in step 1 above, delete `docker-compose.override.yml`, run `git checkout master` and continue from step 2.

## Watchers

Watchers listen to the routing protocols of a live network and send the changes to Topolograph. They run on a Linux host next to your routers, not in this compose stack.

1. Activate the server under **Settings → Activation**, see [the guide](https://docs.topolograph.com/getting-started/activation/). A BMP watcher in the mode **Topology only** needs no activation.
2. Open **Monitoring**, press **+ Add watcher** and run the command the page shows on the watcher host.

To try the BGP view without a watcher, open Topolograph: the generated BGP demo topology loads on the first visit. Walkthrough: `https://topolograph.com/how-to/bgp`.

## Check the signature
Every `vadims06/topolograph` image from version 3.4.0 on is signed. The signature shows that Topolograph published this image and that nobody changed it since. The MCP server, MongoDB and nginx images do not carry this signature.

The check needs [cosign](https://docs.sigstore.dev/cosign/system_config/installation/) 3. Run it in the folder with `docker-compose.yml` and `.env`; `install.sh` puts them into `topolograph/`.

```bash
curl -fsSO https://topolograph.com/static/topolograph-images.pub
openssl pkey -pubin -in topolograph-images.pub -outform DER | sha256sum
# 2e3299887681aeab8767ba6b230f4f9dadd3ee3ac45a5b44abde5304ff7f47ff

cosign verify --key topolograph-images.pub -a name=topolograph -a version=3.4.0 \
  "$(docker compose config --images | grep -m1 vadims06/topolograph:)"
```

Exit code 0 means the signature is valid. Keep `-a name` and `-a version`: without them the signature of another version passes too. With any other exit code do not start the image.

## MCP Server Integration

This Docker setup includes an MCP (Model Context Protocol) server that enables AI agents and Large Language Models to interact with the Topolograph API for network analysis. The MCP server is available at `http://localhost:8000/mcp` and provides tools for:

- Network topology analysis
- OSPF/IS-IS/BGP event monitoring
- Path calculation and backup path analysis
- Graph status and connectivity monitoring
- Node and edge queries

The MCP server automatically connects to the Flask API and supports authentication via API tokens.

## Variables
The application's variables are grouped in .env file
* TOPOLOGRAPH_PORT - the application port
```
TOPOLOGRAPH_PORT=8080 <-- whatever you want, and then open the URL http://localhost:8080/ after re-runing docker-compose up -d
```  
* DNS - accepts IP address of DNS server in order to resolve OSPF RID and show device names on a graph
* DNS_LOOKUP_DEADLINE_SEC - max seconds an upload waits for DNS names (default: 5). Nodes not resolved in time keep their IP as a label
* TOPOLOGRAPH_WEB_API_USERNAME_EMAIL, TOPOLOGRAPH_WEB_API_PASSWORD - credentials for API requests  
* TOPOLOGRAPH_WEB_API_AUTHORISED_NETWORKS - whitelistening IP sources of API requests
* MCP_PORT - MCP server port (default: 8000)  
* TRUSTED_PROXIES - how many reverse proxies stand between the user and Topolograph (default: 1, the bundled nginx), see below

## HTTPS in front of Topolograph
The bundled nginx serves plain HTTP. For HTTPS, put your own proxy with a certificate in front of it and set `TRUSTED_PROXIES` in `.env`. Topolograph takes the user's address from the `X-Forwarded-For` header, and this number tells it which entry to trust:

| Scheme | TRUSTED_PROXIES |
|---|---|
| user → bundled nginx → Topolograph | 1 (default) |
| user → your HTTPS proxy → bundled nginx → Topolograph | 2 |

* Too low: every user appears to come from your proxy, so `TOPOLOGRAPH_WEB_API_AUTHORISED_NETWORKS` and the sign-in limits treat all of them as one.
* Too high: a user can send any address as their own.

Your proxy has to add the user's address and say that the connection is HTTPS. With nginx:
```
server {
    listen 443 ssl;
    server_name topolograph.example.com;
    ssl_certificate     /etc/nginx/certs/topolograph.crt;
    ssl_certificate_key /etc/nginx/certs/topolograph.key;
    client_max_body_size 100M;

    location / {
        proxy_pass http://192.0.2.10:8080; # the Topolograph host and TOPOLOGRAPH_PORT
        proxy_http_version 1.1;
        proxy_set_header Host $http_host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```
Let only your proxy reach `TOPOLOGRAPH_PORT` (a firewall rule). Then apply the change with `docker compose up -d --build`.

## Default credentials
In order to create the user with password from `.env` file and add your networks in allow list (authorised networks) from `TOPOLOGRAPH_WEB_API_AUTHORISED_NETWORKS` variable - run this request  
```
#python3
import requests
res = requests.post('http://localhost:8080/create-default-credentials')
res.json()
{'errors': '', 'status': 'ok'}
```
To test that it works - Open `http://localhost:8080/` in a web-browser, go to `Login/Local login`, use `TOPOLOGRAPH_WEB_API_USERNAME_EMAIL` and `TOPOLOGRAPH_WEB_API_PASSWORD` to login. `API/Authorised source IP ranges` Tab should list your IP ranges.

## Integration with other systems

### NetBox

Hostname mapping can be updated from NetBox via the [Topolograph SDK](https://github.com/Vadims06/topolograph-sdk) or direct API calls. For example, you can query NetBox for device hostnames and push them to Topolograph using the SDK's node-update methods, keeping topology labels in sync with your source of truth.

## About
You can find more info about Topolograph here: https://github.com/Vadims06/topolograph

## Licensing
The [MIT licence](LICENSE) covers the files of this repository: the Compose file, the install script, and the nginx and MongoDB settings.

It does not cover the programs they download. The Docker images of Topolograph and its watchers come under the [Topolograph Suite licence](https://topolograph.com/legal). MongoDB, nginx and the MCP server have licences of their own.
