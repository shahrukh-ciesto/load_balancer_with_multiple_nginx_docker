# Laravel High Availability & Load Balancing

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/laravel/laravel-original.svg" width="65" alt="Laravel" />
  &nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" width="65" alt="Docker" />
  &nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nginx/nginx-original.svg" width="75" alt="Nginx" />
  &nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/redis/redis-original.svg" width="65" alt="Redis" />
  &nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mysql/mysql-original.svg" width="65" alt="MySQL" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Laravel-PHP-red?logo=laravel" alt="Laravel" />
  <img src="https://img.shields.io/badge/Docker-Containerization-blue?logo=docker" alt="Docker" />
  <img src="https://img.shields.io/badge/Nginx-Web%20Server-green?logo=nginx" alt="Nginx" />
  <img src="https://img.shields.io/badge/HAProxy-Load%20Balancer-blue" alt="HAProxy" />
  <img src="https://img.shields.io/badge/Redis-Cache-red?logo=redis" alt="Redis" />
  <img src="https://img.shields.io/badge/MySQL-Database-blue?logo=mysql" alt="MySQL" />
</p>

<p align="center">
  <strong>A practical implementation of load balancing, high availability, health checks, and backend failure handling.</strong>
</p>

## 🚀 About This Project

This project demonstrates how to address a real-world infrastructure
problem using multiple Nginx servers and HAProxy.

The main objective is to prevent a single Nginx server failure from
making the entire application inaccessible.

Multiple Nginx instances run behind HAProxy using Docker and Docker
Compose. HAProxy distributes incoming HTTP requests between available
Nginx servers and checks backend health.

## 1. ❌ Old Architecture — Single Nginx Server

**Problem: Single Point of Failure (SPOF)**

``` text
                    Browser
                       |
                     Nginx
                       |
                 +-----+-----+
                 |           |
               App-1       App-2
                 |           |
                 +-----+-----+
                       |
                     Redis
                       |
                     MySQL
```

### Problems

- Only one Nginx server handles incoming requests.
- If Nginx goes down, the entire application becomes inaccessible.
- App-1 and App-2 may still be running, but users cannot reach them.
- Nginx becomes a Single Point of Failure (SPOF).

## 2. ✅ New Architecture — Multiple Nginx Servers

**Solution: HAProxy Load Balancing**

``` text
                    Browser
                       |
                    HAProxy/Virtual IP/Elastic IP(AWS)
                   /       \
                  /         \
              Nginx-1     Nginx-2
                  |           |
                App-1       App-2
                  |           |
                  +-----+-----+
                        |
                      Redis
                        |
                      MySQL
```

<b>HAProxy:</b> A load balancer that distributes incoming requests between backend servers.<br>
<b>Real IP:</b> Address of an individual server.<br>
<b>Virtual IP:</b> Shared address that can move between servers.<br>
<b>Elastic IP:</b> Static public IPv4 address provided by AWS.

```
Best Example :
Virtual IP = Office phone number: The number stays the same even when the receptionist changes.
HAProxy = Receptionist: Distributes visitors to available departments.
```
### How the Solution Works

1.  The browser sends requests to HAProxy.
2.  HAProxy distributes requests between Nginx-1 and Nginx-2.
3.  Each Nginx server forwards requests to its corresponding Laravel
    application.
4.  HAProxy continuously checks backend health.
5.  If Nginx-1 goes down, HAProxy routes new requests to Nginx-2.
6.  When Nginx-1 recovers, it can rejoin the backend pool after passing
    health checks.

## 3. 🛠️ Technologies Used

| Technology     | Purpose                          |
|----------------|----------------------------------|
| Windows        | Development environment          |
| Laragon        | Local Laravel development        |
| PHP            | Backend programming              |
| Laravel        | Application framework            |
| Docker         | Containerization                 |
| Docker Compose | Container management             |
| HAProxy        | Load balancing and health checks |
| Nginx          | Web server                       |
| Redis          | Cache and session storage        |
| MySQL          | Database                         |

## 4. 🐳 Docker Container Architecture

The project uses seven Docker containers.

| No. | Container | Responsibility                 |
|----:|-----------|--------------------------------|
|   1 | HAProxy   | Traffic distribution           |
|   2 | Nginx-1   | First web server               |
|   3 | Nginx-2   | Second web server              |
|   4 | App-1     | Laravel application instance 1 |
|   5 | App-2     | Laravel application instance 2 |
|   6 | Redis     | Cache and sessions             |
|   7 | MySQL     | Database                       |

## 5. ⚙️ Implementation

Run the following commands from the directory containing your
`docker-compose.yml` or `compose.yaml` file.

### Build Docker images

``` bash
docker compose build
```

### Start all containers

``` bash
docker compose up -d
```

### Check running containers

``` bash
docker compose ps
```

### Run Laravel database migrations

``` bash
docker compose exec app1 php artisan migrate
```

### Generate the Laravel application key when required

Run this from the Laravel application directory or inside the relevant
application container:

``` bash
php artisan key:generate
```

## 6. 🧪 Practical Testing — Load Balancing

Send an HTTP request through HAProxy:

``` powershell
curl.exe -I http://localhost:8080
```

Check the response header:

``` text
X-Nginx-Node: nginx-1
```

Send another request:

``` powershell
curl.exe -I http://localhost:8080
```

Expected response from the other backend:

``` text
X-Nginx-Node: nginx-2
```

**Result:** Load balancing is verified when requests are distributed
between both Nginx servers using the configured Round Robin strategy.
The response header identifies which Nginx backend handled the request.

> **Note:** The exact request sequence depends on the HAProxy
> configuration and backend health. The `X-Nginx-Node` response header
> must be configured by the Nginx or application setup.

## 7. 🔴 Practical Testing — Nginx Server Failure

### Scenario: Nginx-1 Goes Down

Stop Nginx-1:

``` bash
docker compose stop nginx1
```

Send another HTTP request through HAProxy:

``` powershell
curl.exe -I http://localhost:8080
```

Expected response:

``` text
X-Nginx-Node: nginx-2
```

### Expected Result

- Nginx-1 becomes unavailable.
- HAProxy detects the unhealthy backend through its health checks.
- New requests are routed to Nginx-2.
- The application remains accessible through Nginx-2, provided the
  remaining application path and shared dependencies are healthy.

### Restart Nginx-1

``` bash
docker compose start nginx1
```

After Nginx-1 passes the configured health checks, it can rejoin the
backend pool.

## 8. 📊 Testing Summary

| Test Scenario         | Action                   | Expected Result                                              |
|-----------------------|--------------------------|--------------------------------------------------------------|
| Normal operation      | Send HTTP requests       | Traffic is distributed between both Nginx servers            |
| Nginx-1 failure       | Stop Nginx-1             | Requests are handled by Nginx-2                              |
| Nginx-1 recovery      | Start Nginx-1            | Nginx-1 rejoins the backend pool after passing health checks |
| Backend health checks | Simulate backend failure | Unhealthy backend is removed from traffic                    |

## 9. 🎯 Project Outcomes

- Reduced dependency on a single Nginx server.
- Implemented multiple Nginx instances.
- Implemented HTTP load balancing using HAProxy.
- Configured backend health checks.
- Demonstrated unhealthy-backend removal from traffic.
- Tested application availability during an individual Nginx failure.

## 10. 💡 Key Learnings

- High Availability (HA)
- Load Balancing
- Single Point of Failure (SPOF)
- Docker Containerization
- Docker Compose
- Nginx Web Server
- HAProxy Health Checks
- Laravel Application Deployment
- Redis and MySQL Integration
- Backend Failure Simulation

## 11. 🌐 Production Considerations

This project is a local Docker-based demonstration. All containers run
on one Windows machine.

For production deployment, the architecture can be extended with:

- Multiple Nginx servers on separate machines.
- Redundant HAProxy instances or a managed cloud load balancer.
    VIP
- Multiple Laravel application instances.
- Redis High Availability.
- MySQL replication and automatic failover.
- Monitoring, backups, and disaster recovery.

## 🏆 Final Outcome

This project demonstrates how to reduce a single point of failure at the
Nginx layer by running multiple Nginx servers behind HAProxy.

```
When one Nginx server becomes unavailable, HAProxy detects the failure
and routes new requests to a healthy backend.

Don't let one server failure bring down your application.

# Remember this concept forever
Load Balancing is not magic!
- One Nginx down → Other Nginx handles requests.
- Both Nginx down → Application becomes unavailable.
- HAProxy down → Users cannot reach the load balancer.
- Entire machine down → All containers on that machine can become unavailable.
This is why production systems need redundancy at multiple layers, ideally across separate machines or availability zones.

Takeaway: Having two backup employees helps when one is sick. But if both are sick, the shop closes! 😄

SOLUTIONS : Keep two HAProxy servers too(Put this on another building connect with Virtual IP).
                 Browser
                    |
              Virtual IP
                    |
             +------+------+
             |             |
         HAProxy-1      HAProxy-2
          (Active)       (Backup)
             |
       Load Balancing
             |
       +-----+-----+
       |     |     |
      N1    N2    N3
       |     |     |
      App1  App2  App3
       +-----+-----+
             |
         Redis/MySQL
```
