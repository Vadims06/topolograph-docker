# topolograph-docker
This repository runs a self-hosted Topolograph, the same product as https://topolograph.com. LSDB upload, the network graph, paths, failure what-if, MPLS TE CSPF, the BGP topology from BMP, the REST API, the SDK and MCP work right away. Watchers, event history, TE tunnels and SSO are available after the activation of the server.

![Topolograph graph](https://raw.githubusercontent.com/Vadims06/topolograph/master/docs/static/ui/graph-overview.png)

## Quickstart
Install Docker Desktop for Windows/Mac
To get Topolograph Docker up and running run the following commands.

```bash
git clone https://github.com/Vadims06/topolograph-docker.git
cd topolograph-docker
cp env.example .env
docker-compose pull
docker-compose up -d
```
or run `install.sh` script to install Docker if needed and start Topolograph
```bash
sudo ./install.sh
```
or
```bash
curl -O https://raw.githubusercontent.com/Vadims06/topolograph-docker/master/install.sh
chmod +x install.sh
sudo ./install.sh
```

The Topolograph site will be available after a few minutes.
Open the URL `http://localhost:8080/` in a web-browser.

![Upload an LSDB](https://raw.githubusercontent.com/Vadims06/topolograph/master/docs/static/ui/upload-lsdb.png)

## Upgrading MongoDB
Since December 2026 `docker-compose.yml` runs MongoDB 8.0 and pins the Topolograph image to a tag, so `git pull` moves the image and MongoDB together.

An install created before that runs MongoDB 4.2 with the image tag `latest`. Topolograph 3 needs MongoDB 4.4 or later: once it is published as `latest`, such an install no longer starts after `docker-compose pull`. Upgrade MongoDB before that. To stay on Topolograph 2 for now, set `image: vadims06/topolograph:2.73.4` for the `flask`, `flask-socketio` and `flask-create-creds-from-env` services in your `docker-compose.yml`.

First check the CPU:

```bash
grep -m1 -o avx /proc/cpuinfo
```

**Output `avx`: move to MongoDB 8.0.** MongoDB 8.0 cannot open data files written by 4.2: started on them, the `mongodb` container stops with `UPGRADE PROBLEM` and the data stays untouched. Move the data with a dump and a restore:

```bash
# 1. with the old docker-compose.yml (mongo:4.2), dump the Topolograph data
docker-compose up -d mongodb
docker-compose exec -T mongodb sh -c 'mongodump --archive --gzip -u "$MONGO_INITDB_ROOT_USERNAME" -p "$MONGO_INITDB_ROOT_PASSWORD" --authenticationDatabase admin --db "$MONGO_INITDB_DATABASE" --excludeCollection system.users --excludeCollection system.version' > topolograph-mongo42.archive.gz
ls -lh topolograph-mongo42.archive.gz   # must not be empty; keep it until step 4 succeeds
# 2. remove the old data volume
docker-compose down
docker volume ls | grep mongodbdata
docker volume rm <the volume listed above>
# 3. take the new docker-compose.yml and start MongoDB 8.0 with an empty volume
git pull
docker-compose up -d mongodb
# 4. restore, then start everything
docker-compose exec -T mongodb sh -c 'mongorestore --archive --gzip -u "$MONGO_INITDB_ROOT_USERNAME" -p "$MONGO_INITDB_ROOT_PASSWORD" --authenticationDatabase admin' < topolograph-mongo42.archive.gz
docker-compose up -d
```

To go back, check out the previous `docker-compose.yml`, remove the volume again and restore the same archive into MongoDB 4.2.

**No output: move to MongoDB 4.4.** MongoDB 5.0 and later do not start on a CPU without AVX; MongoDB 4.4 does and opens the 4.2 data in place. Take a dump first (step 1 above) and keep it, then:

```bash
git pull
cat > docker-compose.override.yml <<'YAML'
services:
  mongodb:
    image: mongo:4.4
YAML
docker-compose pull
docker-compose up -d
```

`docker-compose.override.yml` is not tracked by git, so later `git pull` runs keep MongoDB 4.4. To go back, delete the file and check out the previous `docker-compose.yml`. MongoDB 4.4 no longer gets security fixes: move the install to a CPU with AVX when you can.

## Watchers

Watchers feed Topolograph with live events. A self-hosted Topolograph must be activated for them.

On an activated server, a watcher is added from the Topolograph UI (Add → Watcher), which shows one install command for the watcher host. To try the BGP view without a watcher, open the demo graph: it carries BGP and EVPN data; walkthrough at https://topolograph.com/docs/rb-bgp.

## MCP Server Integration

This Docker setup includes an MCP (Model Context Protocol) server that enables AI agents and Large Language Models to interact with the Topolograph API for network analysis. The MCP server is available at `http://localhost:8000/mcp` and provides tools for:

- Network topology analysis
- OSPF/IS-IS/BGP event monitoring
- Path calculation and backup path analysis
- Graph status and connectivity monitoring
- Node and edge queries

Tools that read watcher events or event history need a graph from a watcher; the other tools work on uploaded graphs.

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
