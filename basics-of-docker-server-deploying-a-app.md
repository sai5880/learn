# **Understanding Docker, Linux, Servers, and Web Application Deployment**

Imagine you are a first-semester engineering student. You know a little programming, perhaps Python, but you have never deployed an application, used Linux, or understood what happens when somebody opens a website.

Let's start from absolute zero and gradually build a real application.

By the end, you should understand:

1. What a server actually is.
2. What Linux is and why developers use it.
3. How the internet delivers requests to servers.
4. How frontend, backend, and databases communicate.
5. What Docker is and why it exists.
6. What Docker images and containers are.
7. How to deploy a complete Todo application.
8. How to make your application accessible to everyone through a domain name.
9. What happens when 1,000 people use your application simultaneously.
10. What you should learn next.

# **1. First, understand what a server is**

You use applications every day:

- Instagram
- YouTube
- WhatsApp
- Amazon
- Google
- ChatGPT

Have you ever wondered where these applications actually run?

Let's take Instagram as an example.

You open Instagram on your phone. You see posts, profiles, messages, and videos.

But where does all this information come from?

It comes from computers located somewhere in the world, usually inside specialized facilities called data centers.

[Hoe BESIX bedrijfskritische datacenters bouwt - BESIX Infra Nederland](https://images.openai.com/static-rsc-4/Mu7KVO9Kd0nJQdBmesF_2q3gAIfziZM14SbRb9aPXdzimz93ltf1kdAjr0jtazrF2HWPjvzK6rCR3OrCMGe5lci-ZjWapXsy1VuJKPFKUPtdLkbFZNgORLn6pkKBwkDFbeE5QeJcxHaEwUvEAgT6d8IReusk78KTipjYB7vD7Ic?purpose=inline)

[besixinfranederland.nl](https://www.besixinfranederland.nl/nl/news/bouwen-aan-de-digitale-ruggengraat-hoe-besix-de-toekomst-van-de-bouw-van-datacenters-mee-vormgeeft?utm_source=chatgpt.com)

These computers are called **servers**.

A server is simply a computer that provides services or resources to other computers over a network.

Your laptop is also a computer. The difference is primarily how it is being used.

| Your laptop                | Server                                   |
| -------------------------- | ---------------------------------------- |
| Used for personal work     | Used to provide services                 |
| Usually switched off       | Usually runs continuously                |
| Limited users              | Can serve many users                     |
| May have Wi-Fi             | Often has high-speed network connections |
| Usually desktop OS         | Commonly Linux or Windows Server         |
| You initiate most requests | It responds to requests from clients     |

A server isn't necessarily a special type of hardware.

You can turn an ordinary computer into a server by installing appropriate software and configuring networking.

### **Client and server**

Let's say you open YouTube.

Your phone is the client.

YouTube's backend computer is the server.

[How the web works: clients, servers, and browsers · Hyperskill](https://images.openai.com/static-rsc-4/SekujS09zqRD7n7NwbsqcZDCdZS_2UtAVPXJ5_Udr-haVf8h2V8GahOtqYwhx1u75YmEgF9YMUQmJMQtQGzrfG4J-gSibviv1BfKlOKQ8LTkOeARUw9BvXZQuwEjA3vut5Gg5PdH8eb87CPQMeK0h_9E3JusVi-FLrAUdd8qq_8?purpose=inline)

[hyperskill.org](https://hyperskill.org/learn/step/52811?utm_source=chatgpt.com)

The communication looks like this:

```plaintext
Your Phone
   |
   | Request: Show me videos
   |
   v
Internet
   |
   v
YouTube Server
   |
   | Fetch video information
   |
   v
Database
   |
   | Return information
   |
   v
YouTube Server
   |
   | Response: Here are your videos
   |
   v
Your Phone
```

This is called the **client-server architecture**.

The same concept applies to almost every modern web application.

# **2. What is the internet, and how do computers communicate?**

Before understanding deployment, you need to understand a few networking concepts.

### **IP address**

Every computer communicating over an IP network uses an IP address.

For example:

```plaintext
192.168.1.10
```

This could be the private IP address of a computer in your home network.

A public server might have an address such as:

```plaintext
203.0.113.10
```

That address is an example from a reserved documentation range, not an actual production server.

Think of an IP address as an address that helps network traffic reach the correct machine.

### **Domain name**

Remembering IP addresses is inconvenient.

Instead of entering:

```plaintext
142.250.183.14
```

You enter:

```plaintext
google.com
```

This is possible because of DNS.

**DNS = Domain Name System.**

DNS translates domain names into IP addresses.

[DNS Lookup — Check DNS Records Online | DNS Robot](https://images.openai.com/static-rsc-4/NQsteCb419Z5xkiAb2-q7ooxZdIkpzw6ekG4ggj0xMBEp1DRoeKlpTq2yzBTllU9Wr3ZbX1MwD9MXeld4rvka1BCX2heCM99fTmMEiChYyfwZFkezmnLD225zYD1QHZJBIVLeDfOX3B4fIILfv5Sp-fi23WeWYJVJrKXTnfezZY?purpose=inline)

[dnsrobot.net](https://dnsrobot.net/dns-lookup?utm_source=chatgpt.com)

Simplified process:

```plaintext
1. You type example.com

2. Browser asks DNS:
   What is the IP of example.com?

3. DNS returns an IP address.

4. Browser connects to that address.

5. Server responds.
```

DNS is essentially the internet's naming system.

### **Ports**

One computer can run multiple services simultaneously.

For example:

| Port | Common use                     |
| ---- | ------------------------------ |
| 22   | SSH                            |
| 53   | DNS                            |
| 80   | HTTP                           |
| 443  | HTTPS                          |
| 3306 | MySQL                          |
| 5432 | PostgreSQL                     |
| 6379 | Redis                          |
| 8000 | Common Python API development  |
| 8080 | Common application server port |
| 5173 | Common Vite development server |

Think of the IP address as a building address and the port as a particular department inside the building.

For example:

```plaintext
192.168.1.10:8000
```

means port 8000 on the machine at that IP address.

Ports are conventions, not restrictions. A service can often listen on another available port.

### **HTTP and HTTPS**

HTTP is the protocol commonly used for communication between browsers and web servers.

For example:

```http
GET /todos HTTP/1.1
Host: example.com
```

This means:

"Give me the Todo resources."

The server might respond:

```http
HTTP/1.1 200 OK
Content-Type: application/json

[
  {
    "id": 1,
    "title": "Learn Docker",
    "completed": false
  }
]
```

Some important HTTP methods:

| Method | Purpose             | Example            |
| ------ | ------------------- | ------------------ |
| GET    | Read information    | Get todos          |
| POST   | Create information  | Add a todo         |
| PUT    | Replace information | Replace a todo     |
| PATCH  | Partially update    | Mark todo complete |
| DELETE | Delete information  | Delete a todo      |

HTTP is the foundation of most web APIs.

HTTPS is HTTP protected by TLS encryption. It helps protect information exchanged between clients and servers.

# **3. What is Linux?**

[Ubuntu 20.04 release & screenshots | OpenSourceFeed](https://images.openai.com/static-rsc-4/8OVJg_99qYZo7oX9Tm5eHuQdo0di7EIKjAY3asPzt0zfH2UNe__qPm_Y7KQwOfOGjZ4L_smL76Uo1g8Q3dit5OBvqOaCpxKkdgcNXs2LvIRWIrQb1W5EYgLCM5xbbloBmqJBlu8iXgPGUtk70Ks5EYo_gd91Q4Rl_QKcuYHhCkY?purpose=inline)

[opensourcefeed.org](https://www.opensourcefeed.org/ubuntu-20.04-release/?utm_source=chatgpt.com)

Linux is an operating-system kernel.

You probably already know these operating systems:

- Windows
- macOS
- Android
- Linux distributions such as Ubuntu and Debian.

Technically, Linux is the kernel, while Ubuntu, Debian, Fedora, and similar systems package Linux with other software to create complete operating systems.

### **Why do developers use Linux servers?**

Because Linux is:

- Open source.
- Stable and widely used in server environments.
- Highly configurable.
- Well suited to automation.
- Supported by excellent networking and developer tools.
- Available across cloud providers.
- Suitable for running containers.

Linux powers a significant portion of cloud and web infrastructure.

### **Linux directory structure**

Unlike Windows, where you commonly see:

```plaintext
C:\
D:\
E:\
```

Linux has one unified directory tree beginning at `/`.

[Embedded Linux Fundamentals: Kernel, Buildroot, Yocto & Cross-Compilation - Wasil Zafar](https://images.openai.com/static-rsc-4/SftcUrMrCbKr5KwDkcVRrbU4Tr5AR_xXBNHPTfAHdj5PbRUUdzRS19VwMnvo-k-NeVKfTqDNgFJDuRctHp8cya6aw24gvsP9yWg_YccGwdD0wRjSz2VqdrmD53KyRBID21LzPRvV46p4iJtZlXCkzW35_EyP_v8P7bxLHCCPdho?purpose=inline)

[wasilzafar.com](https://www.wasilzafar.com/pages/series/embedded-systems/embedded-systems-linux-fundamentals.html?utm_source=chatgpt.com)

Important directories:

| Directory  | What it contains                                           |
| ---------- | ---------------------------------------------------------- |
| `/`        | Root of the filesystem                                     |
| `/home`    | User home directories                                      |
| `/root`    | Root user's home directory                                 |
| `/etc`     | System configuration                                       |
| `/var`     | Variable data, logs, caches                                |
| `/var/log` | Log files                                                  |
| `/usr`     | Installed system programs and resources                    |
| `/opt`     | Optional application software                              |
| `/tmp`     | Temporary files                                            |
| `/bin`     | Essential user commands (often merged into `/usr/bin`)     |
| `/proc`    | Virtual filesystem exposing process and kernel information |
| `/dev`     | Device interfaces                                          |

### **Linux terminal commands you should know**

You don't need to memorize hundreds of commands initially.

Start with these:

| Command      | What it does                           |
| ------------ | -------------------------------------- |
| `pwd`        | Show current directory                 |
| `ls`         | List files                             |
| `cd`         | Change directory                       |
| `mkdir`      | Create directory                       |
| `touch`      | Create an empty file                   |
| `cat`        | Display file contents                  |
| `nano`       | Edit a text file                       |
| `cp`         | Copy files                             |
| `mv`         | Move or rename files                   |
| `rm`         | Remove files                           |
| `grep`       | Search text                            |
| `find`       | Find files                             |
| `whoami`     | Show current user                      |
| `sudo`       | Run a command with elevated privileges |
| `chmod`      | Change permissions                     |
| `ps`         | View processes                         |
| `top`        | Monitor processes                      |
| `df -h`      | Check disk space                       |
| `free -h`    | Check memory                           |
| `ip addr`    | View network interfaces                |
| `ss -tulpn`  | View listening network sockets         |
| `systemctl`  | Manage system services                 |
| `journalctl` | View system service logs               |

Try these commands on an Ubuntu machine or in WSL on Windows.

### **What is SSH?**

SSH stands for Secure Shell.

It lets you remotely access and control a Linux server securely.

Imagine you rent a server from a cloud provider.

You receive:

```plaintext
Server IP: 203.0.113.10
Username: ubuntu
```

From your Windows terminal:

```bash
ssh ubuntu@203.0.113.10
```

You are now accessing the remote Linux machine through a terminal.

You can install software, edit files, run applications, check logs, and restart services.

This is one of the most important skills in backend deployment.

# **4. What happens inside a Linux server?**

Now imagine you have rented a Linux VPS with:

- 4 CPU cores.
- 8 GB RAM.
- 100 GB SSD.
- Ubuntu 24.04.
- A public IP address.

[VPS Hosting vs AWS: Features, Cost, Comparison](https://images.openai.com/static-rsc-4/I6kfm26rWlUbHBAFvpJcnAWcHFIwM6T0Ca2IOR6IXTveqnlnPWWAlS3JG51-alSENSzrkafhM1hnN3onjN0xIoWiLVBmQwz4oztjsYWnsgxdKuGsASpamaziwpTFh-sj1d4WJllTA7NtPJXIxL5DgSgBKCINULlgx0_Na67Mkjg?purpose=inline)

[monovm.com](https://monovm.com/blog/vps-hosting-vs-aws/?utm_source=chatgpt.com)

What happens when you start a Python application?

Linux manages several important things.

## **A. CPU**

CPU executes instructions.

For example:

```python
total = 10 + 20
print(total)
```

The CPU executes the machine instructions needed to perform these operations.

If 100 users send requests simultaneously, the operating system schedules the work across available CPU cores.

## **B. RAM**

RAM temporarily stores information that running applications need.

For example:

- Python application code loaded into memory.
- Active user sessions.
- Database connection pools.
- Cached information.
- Request-processing data.

Suppose:

| Application                | RAM consumption |
| -------------------------- | --------------- |
| Ubuntu and system services | 700 MB          |
| Python backend             | 500 MB          |
| Frontend server            | 150 MB          |
| PostgreSQL                 | 1 GB            |
| Redis                      | 200 MB          |
| Other services             | 250 MB          |
| **Total**                  | **2.8 GB**      |

Your 8 GB server has approximately 5.2 GB remaining, although actual usable memory also depends on kernel reservations, buffers, and other workloads.

If your applications consume more memory than available, the server may start swapping to disk or terminate processes under memory pressure.

## **C. Storage**

Your SSD stores information permanently.

For example:

- Operating system files.
- Application code.
- Database files.
- Uploaded PDFs.
- Images.
- Logs.
- Backups.

RAM and storage are different.

If you restart your computer, ordinary RAM contents disappear. Persistent disk data remains.

## **D. Processes**

A process is a running program.

For example, after starting these commands:

```bash
python main.py
```

```bash
redis-server
```

```bash
postgres
```

Linux manages separate processes for these programs, although PostgreSQL and other services may also create child processes.

You can inspect processes:

```bash
ps aux
```

Or monitor them live:

```bash
htop
```

## **E. Services**

A service is typically a background process managed by the operating system.

Examples:

- SSH service.
- PostgreSQL service.
- Nginx service.
- Docker service.

Linux commonly uses `systemd` to manage these services.

Check a service:

```bash
sudo systemctl status nginx
```

Start it:

```bash
sudo systemctl start nginx
```

Restart it:

```bash
sudo systemctl restart nginx
```

Enable it at boot:

```bash
sudo systemctl enable nginx
```

This is how you make applications and infrastructure services start automatically when the server boots.

# **5. How exactly is a website request handled?**

This is probably the most important architecture concept in this entire explanation.

Imagine someone opens:

```plaintext
https://todo.example.com
```

Here is what happens.

[What happens when you type https://www.google.com in your browser and press Enter | by Katongole Roy | Medium](https://images.openai.com/static-rsc-4/ndLtJpBD0JqzBLpzwzPmMU2KVdpoqJllnpZXxr_Y4btIEoxBlJEtDb6RoxA2i_a0wDvFE0FYf4HqVbvoz5qpQogc7feJMHlS5TeaKkup1-MFJl23QuZxw_0yzr1IbkJyryfP4lP2x-cBrFohxrvUJ9FGfhJQwSVycj0ZLvki2zo?purpose=inline)

[medium.com](https://medium.com/%40katongole.roy100/what-happens-when-you-type-https-www-google-com-in-your-browser-and-press-enter-c91d7dbcd2f0?utm_source=chatgpt.com)

### **Step-by-step request lifecycle**

**Step 1: Browser**

The user enters:

```plaintext
https://todo.example.com
```

The browser determines that it needs to communicate with the server.

**Step 2: DNS lookup**

DNS resolves `todo.example.com` to your server's public IP address.

**Step 3: Network connection**

The browser establishes a connection with the server.

For HTTPS, TLS negotiation establishes an encrypted connection.

**Step 4: Firewall**

The server's firewall determines whether the connection is allowed.

For example:

- Port 22: SSH allowed from permitted sources.
- Port 80: HTTP allowed.
- Port 443: HTTPS allowed.
- Port 5432: PostgreSQL not publicly accessible.

**Step 5: Nginx**

Nginx receives the HTTP request.

Nginx is a web server and reverse proxy.

It can:

- Serve static files.
- Terminate TLS.
- Forward requests to backend services.
- Apply routing rules.
- Handle certain caching and compression operations.

**Step 6: Backend**

Nginx forwards API requests to your backend.

For example:

```plaintext
GET /api/todos
```

Your FastAPI application receives the request.

**Step 7: Database**

The backend queries PostgreSQL:

```sql
SELECT * FROM todos;
```

PostgreSQL retrieves the records.

**Step 8: Response**

The backend converts the results into JSON.

```json
[
  {
    "id": 1,
    "title": "Learn Linux",
    "completed": false
  }
]
```

Nginx forwards the response to the browser.

The browser displays the result.

**Complete request flow**

**Browser / Client**

todo.example.com

DNS + HTTPS

**Internet / Server firewall**

**Nginx reverse proxy**

Port 443

**Frontend**

React static files

**Backend**

FastAPI :8000

**PostgreSQL database**

Port 5432, internal access

An important distinction: the frontend and backend are not necessarily running on separate computers. They can run on the same VPS, different containers, or completely separate cloud services.

# **6. Now, what is Docker?**

This is where things get interesting.

Imagine you developed a Python application on your laptop.

Your laptop has:

```plaintext
Python 3.14
FastAPI
SQLAlchemy
PostgreSQL client
Redis client
Some Linux dependencies
```

You send your application to another developer.

They try to run it.

But they have:

```plaintext
Python 3.11
Different dependencies
Different operating system
Different environment variables
Different library versions
```

Your application fails.

You say:

"It works on my machine!"

This is a very common software development problem.

Docker was created to help solve this kind of environment inconsistency.

## **What is Docker?**

[Learn How to Develop, Deploy, and Run Your Application with Docker | by Neeraj Kushwaha | Medium](https://images.openai.com/static-rsc-4/vpeCahKUt8HLTzNJcfyZuraqvPe4DYkQcZ6H_bYFxktcjGE9IzKNCy_2wzufjFg1CV4gCPUSKqyNqOP1LsjwqsGi_Ptm9bXovNu4KVQgDh00UrSckl0PXpeQz3Fy185kJss3Wgjsqi7965WWyoiWi3LAsk2u_qRKHUOJ4rIUl0s?purpose=inline)

**Docker**

Docker allows you to package an application and its required dependencies into a standardized unit called a container image.

[Official website](https://www.docker.com/?utm_source=chatgpt.com)

The fundamental idea:

Instead of telling another person:

"Install Python, then install these 20 packages, configure this version, and then start my application."

You tell them:

"Run this Docker image."

Docker packages the application environment so it behaves consistently across compatible environments.

### **What is a container?**

Think of a container as an isolated environment in which an application runs.

[4. Docker Container – ML with Ramin](https://images.openai.com/static-rsc-4/HKAw3ZkFxF8vhLLrM2xpW76ss6A4gVSzW1uhcdoDkbwe5kV9gNwKQh64kYw0u7ETebtOmYU3bZJt1GTh2IBICpJx6P6nczvhzvYPLqzduTxb3YwAVmZ7qr8aei23VZHghXuFxmvWEfYvJO6pEu-rAAjNjQYYYWRVpayoJkUumlE?purpose=inline)

[mlwithramin.com](https://www.mlwithramin.com/blog/docker?utm_source=chatgpt.com)

Imagine your Linux server has:

```plaintext
Linux Server
    |
    |--- Container 1: Python API
    |
    |--- Container 2: React Frontend
    |
    |--- Container 3: PostgreSQL
    |
    |--- Container 4: Redis
```

Each container has its own application process, filesystem view, network configuration, and resource controls.

Containers share the host operating system's kernel. They are not full virtual machines.

### **Container vs virtual machine**

[Lecture 6 - CS50's Computer Science for Lawyers](https://images.openai.com/static-rsc-4/qn7TtQLdhGq2W-9Yx9aeJ0X87HnYqizaLWX1ozWJ7jwBWBC0_5kCtjmFNf1WpXASRxOy8Wu5JR-5fOaOF1AABkCrE9HmMoZ6hy4n64ETTpVBb5jONe5K9-5zyTxt4dB_70ukHpoaJMzFefS__7DUE70DktztEji7srsfpZPOpws?purpose=inline)

**Virtual machine**

Each VM runs a guest operating system on virtualized hardware.

[Enterprise IT Glossary | HPE | HPE](https://images.openai.com/static-rsc-4/GAqZ7e9DOHGRX2_due7-bHJ2pEX6trJr0SZc9HkhX0Ca5r6QM0hZ9V7haBhyqjXTKa8o9THCjGv9iiKwnmu3l_tQrMaPtHLOfhehEFLLpRb8Y3N9pJNyd_6FPHU3pDhD-k1gJaItUCSZ6Voa14DibpubhrTm5jLXpiL5oP_kQs4?purpose=inline)

**Container**

Containers share the host kernel and isolate application environments.

| Feature           | Virtual machine                         | Docker container      |
| ----------------- | --------------------------------------- | --------------------- |
| Guest OS          | Usually required                        | Not required          |
| Kernel            | Guest kernel                            | Host kernel           |
| Startup           | Generally slower                        | Generally faster      |
| Resource overhead | Usually higher                          | Usually lower         |
| Isolation         | Strong hardware virtualization boundary | OS-level isolation    |
| Typical use       | Entire machine environments             | Application packaging |

Containers are not automatically a security boundary equivalent to a VM. They require proper security configuration.

# **7. Four Docker concepts you must understand**

There are four terms that every developer should know.

## **1. Dockerfile**

A Dockerfile is a set of instructions for building an image.

Example:

```dockerfile
FROM python:3.14-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

Explanation:

| Instruction | Meaning                                 |
| ----------- | --------------------------------------- |
| `FROM`      | Select the base image                   |
| `WORKDIR`   | Set the working directory               |
| `COPY`      | Copy files into the image               |
| `RUN`       | Execute commands while building         |
| `EXPOSE`    | Document the container's listening port |
| `CMD`       | Define the default startup command      |

Notice that `EXPOSE` doesn't actually publish a port to the outside world. Port publishing is configured when running a container.

## **2. Docker image**

An image is the packaged template from which containers are created.

Build an image:

```bash
docker build -t my-backend .
```

Now Docker has an image called:

```plaintext
my-backend
```

An image is not the running application. It is the packaged blueprint.

## **3. Docker container**

Create a running container from that image:

```bash
docker run -d -p 8000:8000 my-backend
```

Here:

- `-d`: Run in the background.
- `-p`: Publish a host port to a container port.
- First `8000`: Host port.
- Second `8000`: Container port.

Now you can access the API through:

```plaintext
http://localhost:8000
```

## **4. Docker Hub / Container Registry**

Where do you store images so another server can download them?

You use a container registry.

Examples:

- Docker Hub.
- GitHub Container Registry.
- Amazon ECR.
- Google Artifact Registry.

Typical workflow:

```plaintext
Your Laptop
    |
    | Build Docker image
    v
Docker Image
    |
    | Push
    v
Container Registry
    |
    | Pull
    v
Production Server
    |
    | Run
    v
Container
```

# **8. Let's build a real Todo application using Docker**

Now let's combine everything.

We will build an application with three components:

1. React frontend.
2. Python FastAPI backend.
3. PostgreSQL database.

[BootcampCode 3.02: React Setup | by PrimerPy | Jan, 2026 | Medium](https://images.openai.com/static-rsc-4/cOUIhR5tElQdSKoyazuui2O8dJzXC_OYVuSf9pdou3gwBCxYBsYBVcOvFYtQlWK5Tjgm-0cs9vWD3CpEh05IHFb6oO3j6OrGX139qkjpvY3XxCeoc4xlRn2kct1fhgymXnSZWIXYopSR20QoDsAPHlrQkLJKAUFEo9W5siuq33s?purpose=inline)

[primerpy.medium.com](https://primerpy.medium.com/bootcampcode-3-02-react-setup-80179b60c68e?utm_source=chatgpt.com)

### **What each component does**

[File:React-icon.svg - Wikimedia Commons](https://images.openai.com/static-rsc-4/tjuq8CSZsQxTIdZtFonmGxDMC9ab1kuxbAMTay7xUOjRnFzy6g3DFGnUmpXhbemPkyGR0_vElHKNIctox1iYcGqay3smAf4wC32agNSKIrsOtt8AiamAsaeUtHPTJ31PQ8fxzKCF2EoPNk1sxzHFAlF7n9f5TlmeZ-h4QMBDzyY?purpose=inline)

**Frontend: React**

Displays the Todo interface, accepts user input, and communicates with the backend.

[FastAPI Training with Certification \[September\]](https://images.openai.com/static-rsc-4/VcQXdURO9Y8AezDe0RloMnYY_LpHu-4YJvzyGWVm3S_XLVPM1Ei_dzb4O2yDlWQYbozQ0nkegg6JLY21Z1KtTPf30tiGkKdoRhjMALQ2mFjmuS2i5CHSijsKWtRAREjq_d83szvP03a5PSIwzbyV6oaFn-aUsuwk_veTnAF3Mls?purpose=inline)

**Backend: FastAPI**

Receives requests, validates data, executes business logic, and communicates with PostgreSQL.

[Homepage | DAO Systems Latino América](https://images.openai.com/static-rsc-4/S5rfUWpdahNrwuWj5WLrEglYfYQvGIihldTZtMXN3rhPAz_mzayK7AxRC9-_byOkD6dL65Y3EHx7iVS75PihiX34gaj0l8Dg2MOftoc5qTVT_Yie_nrO0ZAKPUEmmZ0hNjxtiqFUvnpqbHXBoJrQDmWvrpzzPSZUtb2UU8KpMPw?purpose=inline)

**Database: PostgreSQL**

Stores Todo records permanently.

## **Step 1: Create the project**

Your project will look like this:

```plaintext
todo-app/
│
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   ├── index.html
│   └── Dockerfile
│
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   └── Dockerfile
│
├── nginx/
│   └── default.conf
│
├── docker-compose.yml
└── .env
```

## **Step 2: Create the backend**

Inside `backend/requirements.txt`:

```plaintext
fastapi
uvicorn[standard]
sqlalchemy
psycopg[binary]
```

Inside `backend/main.py`:

```python
import os

from fastapi import FastAPI
from sqlalchemy import create_engine, text

app = FastAPI()

DATABASE_URL = os.environ["DATABASE_URL"]

engine = create_engine(DATABASE_URL)

@app.get("/api/todos")
def get_todos():
    with engine.connect() as connection:
        result = connection.execute(
            text("SELECT id, title, completed FROM todos ORDER BY id")
        )

        return [
            dict(row._mapping)
            for row in result
        ]


@app.post("/api/todos")
def create_todo(title: str):
    with engine.begin() as connection:
        connection.execute(
            text("INSERT INTO todos (title) VALUES (:title)"),
            {"title": title}
        )

    return {"message": "Todo created"}
```

This is a simplified teaching example. A production API should use request schemas, proper validation, authentication, error handling, and pagination.

## **Step 3: Create the backend Dockerfile**

Inside `backend/Dockerfile`:

```dockerfile
FROM python:3.14-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

This tells Docker how to package the FastAPI application.

## **Step 4: Create the frontend**

Inside `frontend/src/App.jsx`:

```javascript
import { useEffect, useState } from "react";

function App() {
  const [todos, setTodos] = useState([]);
  const [title, setTitle] = useState("");

  async function loadTodos() {
    const response = await fetch("/api/todos");
    const data = await response.json();

    setTodos(data);
  }

  async function addTodo() {
    if (!title.trim()) return;

    await fetch(
      `/api/todos?title=${encodeURIComponent(title)}`,
      { method: "POST" }
    );

    setTitle("");
    loadTodos();
  }

  useEffect(() => {
    loadTodos();
  }, []);

  return (
    <main>
      <h1>My Todo App</h1>

      <input
        value={title}
        onChange={(e) => setTitle(e.target.value)}
        placeholder="Enter a task"
      />

      <button onClick={addTodo}>
        Add Todo
      </button>

      <ul>
        {todos.map((todo) => (
          <li key={todo.id}>
            {todo.title}
          </li>
        ))}
      </ul>
    </main>
  );
}

export default App;
```

The frontend calls the backend using HTTP requests.

## **Step 5: Create frontend Dockerfile**

Inside `frontend/Dockerfile`:

```dockerfile
FROM node:22-alpine AS builder

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build

FROM nginx:alpine

COPY --from=builder /app/dist /usr/share/nginx/html

EXPOSE 80
```

This uses a technique called **multi-stage builds**.

First stage:

- Installs Node.js dependencies.
- Compiles the React application.

Second stage:

- Copies the generated static files.
- Uses Nginx to serve them.
- Doesn't need Node.js in the final runtime image.

## **Step 6: Configure Nginx**

Inside `nginx/default.conf`:

```nginx
server {
    listen 80;

    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://backend:8000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

This configuration serves the React application and forwards `/api/` requests to FastAPI.

Notice:

```nginx
proxy_pass http://backend:8000;
```

Where did `backend` come from?

It is the Docker Compose service name. Docker Compose provides internal DNS so containers can find one another by service name.

## **Step 7: Create Docker Compose**

This is the most important file in our example.

Docker Compose allows you to define and run multiple related containers together.

Inside `docker-compose.yml`:

```yaml
services:

  frontend:
    build: ./frontend
    ports:
      - "80:80"
    depends_on:
      - backend
    networks:
      - app-network

  backend:
    build: ./backend
    environment:
      DATABASE_URL: postgresql+psycopg://todo_user:${DB_PASSWORD}@database:5432/todo_db
    depends_on:
      database:
        condition: service_healthy
    networks:
      - app-network

  database:
    image: postgres:17
    environment:
      POSTGRES_USER: todo_user
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: todo_db
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./database/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U todo_user -d todo_db"]
      interval: 5s
      timeout: 3s
      retries: 10
    networks:
      - app-network

volumes:
  postgres-data:

networks:
  app-network:
```

Create `database/init.sql`:

```sql
CREATE TABLE IF NOT EXISTS todos (
    id SERIAL PRIMARY KEY,
    title TEXT NOT NULL,
    completed BOOLEAN DEFAULT FALSE
);
```

Create `.env`:

```env
DB_PASSWORD=replace_with_a_strong_random_password
```

Don't commit `.env` to Git.

### **What just happened?**

You defined three services:

| Service  | Container responsibility | Port            |
| -------- | ------------------------ | --------------- |
| frontend | React + Nginx            | 80              |
| backend  | FastAPI                  | 8000 internally |
| database | PostgreSQL               | 5432 internally |

You also defined:

- A private Docker network.
- Persistent database storage.
- A database health check.
- Service dependencies.

**Your Docker Compose environment**

**Docker network: app-network**

Private

**Frontend**

Nginx :80

**Backend**

FastAPI :8000

**PostgreSQL**

:5432

**Persistent volume: postgres-data**

Database data survives container replacement and restart, but not deletion of the volume or loss of its underlying storage.

## **Step 8: Run everything**

Open your terminal inside the `todo-app` directory.

Run:

```bash
docker compose up --build -d
```

Docker will:

1. Build the React frontend image.
2. Build the FastAPI backend image.
3. Pull the PostgreSQL image.
4. Create a Docker network.
5. Create persistent database storage.
6. Start the database and wait for its health check.
7. Start the backend.
8. Start the frontend.

Now open:

```plaintext
http://localhost
```

Application running

Your Todo application should be accessible.

### **Useful Docker commands**

| Command                      | Purpose                                        |
| ---------------------------- | ---------------------------------------------- |
| `docker ps`                  | List running containers                        |
| `docker ps -a`               | List all containers                            |
| `docker images`              | List downloaded/built images                   |
| `docker logs backend`        | Read backend logs                              |
| `docker exec -it backend sh` | Enter a container shell                        |
| `docker stop CONTAINER`      | Stop a container                               |
| `docker restart CONTAINER`   | Restart a container                            |
| `docker compose up -d`       | Start services                                 |
| `docker compose down`        | Stop and remove Compose containers and network |
| `docker compose down -v`     | Also delete Compose-managed volumes            |
| `docker compose build`       | Build images                                   |
| `docker stats`               | Monitor container resources                    |

The example commands using `backend` assume the container has that name; with Compose, `docker compose logs backend` and `docker compose exec backend sh` are safer and more portable.

# **9. How do you deploy this Todo application to a real Linux server?**

So far, everything has run on your laptop.

Now let's make it available to people across the internet.

You need a server.

## **Step 1: Rent a VPS**

A VPS is a Virtual Private Server.

Think of it as renting a portion of a powerful physical server.

Providers include:

[Digital ocean spaces - Cloudkul](https://images.openai.com/static-rsc-4/B7UxaAryTSxb9BXdEVwhJ05T7EsnwyfK8EhCgdqlVWYuTCnpBFkv0Sy4qmcyFrYBjleYBLp-jK-PtjTRr3xJY0sxh-dIRJUSUvprdWC4k09vgZINf91gwqO0pLqndibCsagEwPmlZlKhD0DcFKmRuRkX4i-IHPvuHKjDrqGSxaw?purpose=inline)

**DigitalOcean**

[Website](https://www.digitalocean.com/?utm_source=chatgpt.com)

[Solving Infrastructure Challenges: Real Use Cases in On-Prem, Bare Metal, and Hybrid Environments. | Cycle.io](https://images.openai.com/static-rsc-4/DBlyp-IgNmKSbWhdhjLrsHAPaC4hnODYeoJXgKr2AYsXXwMTBnDcn8E_Z94uox9wtZEmWUGvh9VhvaajdCZjtJft6OeyeD4rgCDlXIDa6-Hzbm5fcq-dGjUIA46fuAxKGFSGHa7gMpbxluFt0ZvKOLa1BeSGaaIT5x3IKpCWC0g?purpose=inline)

**Hetzner**

[Website](https://www.hetzner.com/?utm_source=chatgpt.com)

[What is AWS ? | Amazon Web Services](https://images.openai.com/static-rsc-4/Eud2yu2DgULCRYbHRKmuvo563GuttHdt542OzwX6NtPcw8mf2D2ltOz1CmUuJ36ntphHPDadmlQBgGIHkhQsInVri9ehiPBAnb-JX132eUQPs438ZhTAngMcsgmntMFkjscXDV0IHwnfYwNceCQ8pf2hkXSGjR8tBbbiL9LfLok?purpose=inline)

**AWS**

[Website](https://aws.amazon.com/?utm_source=chatgpt.com)

[Google Cloud 情報まとめ #GoogleCloud - Qiita](https://images.openai.com/static-rsc-4/mxOEPKzGT6vdpRO0RbsvQnr5sLS3zrpbnrx_QALyQVctn-Uk7OZ8SzsC3R-2o4MglUrIj8st_lmmSRu1v9UJmN5ZutorhoM4ojEFOJO7pm55VO_8Db6Y31xIg6WPJ5I8FFxhLlDdXuBe4Pgl2n-36R05gKIo6o-c-wnPaLeF7DY?purpose=inline)

**Google Cloud**

[Website](https://cloud.google.com/?utm_source=chatgpt.com)

For learning, an Ubuntu VPS with 2 CPU cores and 4 GB RAM is a reasonable starting environment for this small example, depending on workload.

## **Step 2: Connect to your server**

```bash
ssh ubuntu@YOUR_SERVER_IP
```

You are now inside your remote Linux server.

## **Step 3: Install Docker**

On Ubuntu, follow Docker's official installation instructions:

[Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/?utm_source=chatgpt.com)

Verify:

```bash
docker --version

docker compose version
```

## **Step 4: Upload your application**

You can use Git:

```bash
git clone YOUR_REPOSITORY_URL

cd todo-app
```

Alternatively, use SCP or another secure file transfer method.

## **Step 5: Configure the environment**

Create your `.env` file on the server.

```bash
nano .env
```

Set a strong database password.

## **Step 6: Start the application**

```bash
docker compose up --build -d
```

Your application is now running on the VPS.

You can initially test:

```plaintext
http://YOUR_SERVER_IP
```

Make sure your cloud firewall and Linux firewall allow the intended public traffic.

## **Step 7: Connect a domain**

Suppose you purchased:

```plaintext
mytodoapp.com
```

In your domain provider's DNS settings, create:

| Type | Name | Value          |
| ---- | ---- | -------------- |
| A    | @    | YOUR_SERVER_IP |
| A    | www  | YOUR_SERVER_IP |

DNS propagation may take some time.

Now your domain resolves to your server.

## **Step 8: Enable HTTPS**

For a learning deployment, you can use Certbot with Nginx installed directly on the host, or use a reverse-proxy container such as Caddy or Traefik that manages certificates.

Your final architecture becomes:

[Marcos Almaguer | Portfolio](https://images.openai.com/static-rsc-4/wwYqOQbTEN-rRCJ00h8LSw54qehtCKe2FaSh6ysJfeaEzifi_UZEC2lWz0b4qpfHAKE1d7F2fo8Yqn2LADhwiJnK_E8YDmnFv3MjKHFOItM56Q027Gec02Ah91RLS51kQ4mqn1nWmYmqUBQ60y-nBexXOT2Uvf-Ym6opHXcFoI4?purpose=inline)

[marcosbyte.com](https://marcosbyte.com/?utm_source=chatgpt.com)

```plaintext
User's Browser
      |
      v
mytodoapp.com
      |
      v
DNS
      |
      v
Public Server IP
      |
      v
Cloud Firewall
      |
      v
Nginx / Caddy
      |
      | HTTPS
      |
      +-------------------+
      |                   |
      v                   v
React Frontend        FastAPI Backend
                          |
                          v
                      PostgreSQL
                          |
                          v
                    Persistent Volume
```

Only the public web ports should be exposed. Keep PostgreSQL inaccessible from the public internet.

**One production consideration:** the sample application needs improvements before public use: authentication, authorization, request validation, CSRF considerations where applicable, database migrations, backup and restore testing, health checks, rate limiting, and secure secrets management.

# **10. What happens when you restart your server?**

This is something beginners often misunderstand.

Suppose your VPS restarts because of a maintenance operation.

What happens?

| Component          | What happens                                     |
| ------------------ | ------------------------------------------------ |
| Ubuntu             | Starts again                                     |
| Docker daemon      | Starts if enabled                                |
| Docker containers  | Restart according to their restart policy        |
| PostgreSQL data    | Remains in persistent storage                    |
| Application memory | Lost and rebuilt                                 |
| Logs               | Persist according to their logging configuration |

For production, add restart policies to your Compose services:

```yaml
services:
  backend:
    restart: unless-stopped

  frontend:
    restart: unless-stopped

  database:
    restart: unless-stopped
```

This instructs Docker to restart containers after unexpected exits and daemon/server restarts, subject to the restart policy.

**Remember:** Docker containers are replaceable. Database storage must be persistent.

This is why Docker volumes are important.

# **11. What happens when 1,000 people access your application?**

Let's say you launched your Todo application and 1,000 people started using it.

Can your server handle that?

It depends on:

- CPU.
- RAM.
- Database performance.
- Application architecture.
- Network capacity.
- Number of database connections.
- Request complexity.

You need to understand some additional infrastructure concepts.

## **Load balancer**

Imagine you have three backend servers.

Instead of sending all requests to one server, a load balancer distributes requests among them.

[That One Diagram You Must Always Make in a System Design Interview](https://images.openai.com/static-rsc-4/2q0BWOGwLlRLzlcoMiKdmrbdWy64_0YZx-IbTzFlOZvedve94nB0OQ7SDtmCuvpN4APj2v43jzvm572DFo1JxmfawBKR-7dcp8Ap6k_8oBlMt6-hrFsHjx32lM3DvgCyXwdaH9MWgMXfR-tWd3BbdrD8H6GXEqmcUCa4GHsbELw?purpose=inline)

[designgurus.substack.com](https://designgurus.substack.com/p/that-one-diagram-you-must-always?utm_source=chatgpt.com)

```plaintext
           1,000 Users
                |
                v
          Load Balancer
                |
       -------------------
       |        |        |
       v        v        v
    Server 1 Server 2 Server 3
       |        |        |
       -------------------
                |
                v
           PostgreSQL
```

This improves capacity and can improve availability.

## **Horizontal vs vertical scaling**

**Vertical scaling:** Give your existing server more resources.

For example:

```plaintext
Before:
2 CPU cores, 4 GB RAM

After:
8 CPU cores, 16 GB RAM
```

**Horizontal scaling:** Add more servers.

```plaintext
Before:
1 backend server

After:
4 backend servers
```

| Vertical scaling          | Horizontal scaling               |
| ------------------------- | -------------------------------- |
| Increase server resources | Add more servers                 |
| Simpler initially         | More infrastructure complexity   |
| Has hardware limits       | Can expand across machines       |
| Useful for many workloads | Useful for distributed workloads |

## **Redis**

Suppose 1,000 people repeatedly request the same information.

Instead of querying PostgreSQL every time, you may cache frequently accessed information in Redis.

[Redis 102: Mastering API Caching Strategies, TTL Expiration & Cache Stampede Prevention | by Samuel Tuoyo | Feb, 2026 | Medium](https://images.openai.com/static-rsc-4/zipFqqHFOQpMuIX14naDCGZGKuuum9btr6tGYmw427J_SpZYe7kmZxxViLBcCjPzwugI1taOBRBQGRptjyByOgrlnOHP5axTXQVskkDV2ssAReglt_TQ5ClUQXOjz6lFCxbCMPac8ACoWGvrSHB48WsX_zTYIbJhhOunk6yUzfc?purpose=inline)

[medium.com](https://medium.com/%40samueltuoyo9082/redis-102-mastering-api-caching-strategies-ttl-expiration-cache-stampede-prevention-7fae97aa2dde?utm_source=chatgpt.com)

Redis is an in-memory data store commonly used for:

- Caching.
- Session storage.
- Rate limiting.
- Temporary data.
- Distributed coordination.

## **Message queues**

Imagine a user uploads a PDF.

You need to:

1. Store the PDF.
2. Extract its text.
3. Run OCR.
4. Send the text to an AI model.
5. Store the results.
6. Notify the user.

You shouldn't necessarily make the user wait for all six steps to finish.

Instead:

```plaintext
User uploads PDF
       |
       v
Backend receives PDF
       |
       v
Message Queue
       |
       v
Background Worker
       |
       v
Extract PDF / OCR / AI
       |
       v
Database
       |
       v
Notify User
```

Technologies to learn:

- RabbitMQ
- Apache Kafka
- Redis Streams
- Celery
- AWS SQS

This is how many production applications process lengthy operations.

# **12. Other infrastructure concepts every backend developer should know**

Here is your infrastructure vocabulary.

| Technology / concept | What it means                                   |
| -------------------- | ----------------------------------------------- |
| VPS                  | A virtual server rented from a hosting provider |
| Bare metal           | Physical server hardware                        |
| Cloud computing      | Renting computing infrastructure and services   |
| Docker               | Application containerization                    |
| Docker Compose       | Running multiple related containers             |
| Kubernetes           | Container orchestration                         |
| Nginx                | Web server and reverse proxy                    |
| Caddy                | Web server with automated HTTPS capabilities    |
| DNS                  | Translates domain names into IP addresses       |
| SSL/TLS              | Encryption for network communication            |
| SSH                  | Secure remote server access                     |
| Firewall             | Controls network traffic                        |
| PostgreSQL           | Relational database                             |
| Redis                | In-memory data store                            |
| RabbitMQ             | Message broker                                  |
| Kafka                | Distributed event streaming platform            |
| CI/CD                | Automated testing and deployment pipelines      |
| Git                  | Version control                                 |
| GitHub Actions       | CI/CD automation                                |
| Prometheus           | Metrics collection                              |
| Grafana              | Monitoring dashboards                           |
| Loki                 | Log aggregation                                 |
| S3                   | Object storage                                  |
| CDN                  | Distributes content closer to users             |
| Load balancer        | Distributes incoming traffic                    |
| Reverse proxy        | Routes requests to internal services            |
| Backup               | Recoverable copies of important data            |

## **How GitHub Actions fits into deployment**

Imagine you change one line of your backend code.

Do you want to manually log in to your VPS, pull the code, rebuild Docker images, and restart everything every time?

You can automate this.

[CI/CD - GitHub Actions và các kiến thức cơ bản](https://images.openai.com/static-rsc-4/_g2pUtSFnZTaMOqzqFS8foFmhN_WcxD158UzibkqVlIqh4kmB9_cd2dPHPC8gzZr03AQuna-gVSKx_l9kmJR6QPhR9Kh5ACkluVTZPlo0GaiVskyf-_y9ZBb3ItnINlCqjmYVtPD6Sbi78NHON3caWGZ0V4AzxMvR_oml1JEZzE?purpose=inline)

[viblo.asia](https://viblo.asia/p/cicd-github-actions-va-cac-kien-thuc-co-ban-EoW4oRMrVml?utm_source=chatgpt.com)

Typical process:

```plaintext
Developer writes code
         |
         v
     Git Commit
         |
         v
   GitHub Repository
         |
         v
   GitHub Actions
         |
         v
   Run Automated Tests
         |
         v
   Build Docker Image
         |
         v
 Push to Container Registry
         |
         v
   Deploy to VPS
         |
         v
    Application Updated
```

This is called a CI/CD pipeline.

- CI = Continuous Integration.
- CD = Continuous Delivery or Continuous Deployment.

Useful resource: [GitHub Actions documentation](https://docs.github.com/en/actions?utm_source=chatgpt.com).

# **13. Linux practical knowledge: what happens when something goes wrong?**

This is where you start becoming a backend engineer rather than just somebody who writes API endpoints.

Suppose your website is not working.

You SSH into your server.

What do you check?

Here is a useful troubleshooting checklist.

| Problem                           | Command                        |
| --------------------------------- | ------------------------------ |
| Is the server running out of RAM? | `free -h`                      |
| Is disk storage full?             | `df -h`                        |
| Which process uses CPU?           | `htop`                         |
| Which ports are listening?        | `sudo ss -tulpn`               |
| Is Docker running?                | `sudo systemctl status docker` |
| Which containers are running?     | `docker ps`                    |
| Why did the backend crash?        | `docker compose logs backend`  |
| Is Nginx working?                 | `sudo systemctl status nginx`  |
| What are system errors?           | `sudo journalctl -p err -b`    |
| Can the backend respond locally?  | `curl http://localhost:8000/`  |

### **Understanding Linux permissions**

Linux has a user and group permission system.

Run:

```bash
ls -l
```

Example:

```plaintext
-rw-r--r-- 1 ubuntu ubuntu 1024 main.py
```

The permission structure means:

```plaintext
Owner: Read + Write
Group: Read
Others: Read
```

Common permissions:

| Permission | Number | Meaning                           |
| ---------- | ------ | --------------------------------- |
| Read       | 4      | View contents                     |
| Write      | 2      | Modify contents                   |
| Execute    | 1      | Execute file / traverse directory |

For example:

```bash
chmod 755 script.sh
```

This grants the owner read/write/execute and the group and others read/execute.

Be careful with `chmod 777`. Giving everyone full permissions is generally not an appropriate solution to permission errors.

### **What is a process manager?**

Suppose you run:

```bash
python main.py
```

And close your SSH terminal.

Your application might terminate because it was attached to that session.

Production applications should be managed by something that handles process lifecycle, restarts, and startup configuration.

Examples:

- systemd.
- Docker restart policies.
- Kubernetes.
- Process managers such as Supervisor.

With Docker, container restart policies are commonly used to keep applications running.

# **14. The complete picture: how a real production application works**

Let's put everything together.

[How to Ace Bitly System Design Question | Sameer Bhardwaj posted on the topic | LinkedIn](https://images.openai.com/static-rsc-4/1NVi7KTqPG88ZtWP_oSgFK1_UKf86GqoA2QYei4J4EXgN4cwDK6gY_IphTsXS8j4BJeYbiwy0yqx9q7zDc2L06R8NUcMHXZs_D6Bj7smgkjlDWuV3-Qgo8hq13KsbGOSWHLXvZvxgMU4Be7qnGv0Ak30R5d-Id88d7PR936844M?purpose=inline)

[linkedin.com](https://www.linkedin.com/posts/sameer-bhardwaj1298_if-you-want-to-ace-the-bitly-url-shortener-activity-7383833980300746752-0OgO?utm_source=chatgpt.com)

A larger application might have this architecture:

```plaintext
                  USERS
                    |
                    v
                  DNS
                    |
                    v
                   CDN
                    |
                    v
              WAF / Firewall
                    |
                    v
              LOAD BALANCER
                    |
                    v
               API GATEWAY
                    |
         -------------------------
         |           |           |
         v           v           v
      FRONTEND    BACKEND    AUTH SERVICE
                    |
           -----------------
           |       |       |
           v       v       v
         Redis  PostgreSQL  Kafka
                   |
                   v
              Object Storage
                   |
                   v
              BACKGROUND WORKERS
                    |
                    v
               AI / OCR SERVICES

           Monitoring and Logging
                    |
                    v
             Prometheus / Grafana
```

Not every application needs all these components.

A small application may need only:

```plaintext
Domain → Nginx → FastAPI → PostgreSQL
```

A larger application may eventually require load balancing, caching, message queues, multiple services, and orchestration.

**Start simple. Add infrastructure when the problem actually requires it.**

# **15. Your first-semester-to-backend-engineer learning roadmap**

I would teach these subjects in the following order.

# **Backend and infrastructure roadmap**

1. **Computer fundamentals**

   Foundation

   Learn:
   - CPU, RAM, SSD.
   - Operating systems.
   - Processes and threads.
   - Filesystems.
   - Programming fundamentals.
   - Client-server architecture.
2. **Linux fundamentals**

   Learn:
   - Ubuntu installation.
   - Terminal commands.
   - Files and directories.
   - Users and permissions.
   - Processes and services.
   - SSH.
   - Networking basics.

   Practical target: Manage your own Ubuntu machine using only the terminal.
3. **Networking fundamentals**

   Learn:
   - IP addresses.
   - Private vs public IP.
   - DNS.
   - TCP vs UDP.
   - Ports.
   - HTTP and HTTPS.
   - TLS.
   - Firewalls.
   - Reverse proxies.

   Practical target: Understand what happens when someone opens a website.
4. **Backend development**

   Learn:
   - Python.
   - FastAPI.
   - REST APIs.
   - HTTP methods.
   - Authentication.
   - PostgreSQL.
   - SQL.
   - Database transactions.
   - Redis.

   Practical target: Build a complete Todo API.
5. **Frontend development**

   Learn:
   - HTML.
   - CSS.
   - JavaScript.
   - React.
   - API integration.
   - Browser developer tools.

   Practical target: Connect a React frontend to your Todo API.
6. **Docker and deployment**

   Learn:
   - Dockerfiles.
   - Images.
   - Containers.
   - Volumes.
   - Networks.
   - Docker Compose.
   - Container registries.
   - Nginx.
   - Domain configuration.
   - HTTPS.

   Practical target: Deploy your complete Todo application on a VPS.
7. **Production engineering**

   Learn:
   - Git and GitHub.
   - CI/CD.
   - Logging.
   - Monitoring.
   - Backups.
   - Security.
   - Load balancing.
   - Scaling.
   - Message queues.

   Practical target: Build a deployment pipeline and operate your application reliably.
8. **Advanced distributed systems**

   Learn:
   - Microservices.
   - Event-driven architecture.
   - Kafka.
   - Kubernetes.
   - gRPC.
   - Distributed tracing.
   - High availability.
   - Fault tolerance.

   Practical target: Understand how large production systems are designed.

## **16. Resources to learn these subjects**

These are good starting points, including free resources.

[2016年6月8日　Linux初心者にたのしいジャーニーを! オンライン学習サイト「Linux Journey」 | gihyo.jp](https://images.openai.com/static-rsc-4/cVEy3PHjq-diZnITfP5fRX2ORldYpZoq70RdmjBciRAyTZRLhP6YM3JoWAzKHPGje43qWNZp3SkiHLgz-Ke7--ZDXsJR6VffbmUz9yCge_3dg_VRV825Ej3L21jqR8g1z6j3ORDqCfiawSTjD8fvufyVXvtCLn3P8snaJsihtQg?purpose=inline)

**Linux Journey**

Beginner-friendly Linux lessons, commands, filesystem, processes, permissions.

[Start Linux Journey](https://linuxjourney.com/?utm_source=chatgpt.com)

[Learning Basics: Over The Wire (Bandit -> Level 1 → Level 17) | by apex | Medium](https://images.openai.com/static-rsc-4/rmM-TqgenDxLw03i6y2DmIWCpbMldI0m0Xj2_aVPkqa05uPOFtpuORZVOsIYoMHLU7Y-X7CsWLDpt0Bi3aBSv-C-Luv_s8zkWHqGDvk_un9QPAsdJdJ6KbPXlUA8xDLKnHAWN0HGGAwXvaYqorjF_-fhevGiuP_gaWTKRnKq88g?purpose=inline)

**OverTheWire: Bandit**

Learn Linux through practical terminal challenges.

[Start Bandit](https://overthewire.org/wargames/bandit/?utm_source=chatgpt.com)

[Erste Schritte mit Docker für die Remoteentwicklung mit Containern | Microsoft Learn](https://images.openai.com/static-rsc-4/tDf4NXUcqdhSfG5cZ6XHKVjpERdqUqkrJW5USdie7mCPjGwBPiHdR83IhwbZQw443WZBqE_hjdfRaarDXubOg3tOa_0qzih2rJMv_FTiz5fWf4I_brNqxtMzhTTlo2vegAjMF1yvi-psGa5ZSw9b7mtze-nfwLhA3cJGmbKmobc?purpose=inline)

**Docker Get Started**

Official Docker tutorials covering images, containers, and Compose.

[Docker tutorials](https://docs.docker.com/get-started/?utm_source=chatgpt.com)

[Mozilla launches MDN Plus with tiered subscription model costing up to $10 - Neowin](https://images.openai.com/static-rsc-4/tOXCQI7fc526U29Eho7J64jU_CDyl5C1FSeg-CLRy1CmRnSuCtqzW1LO_NKN8ukxKm2-JMG9OUJ42rMNjaF2QXddBnu1dClVPZwTHyofvirIOOZOM6iwVNUMxPPSxZ3Pkha_8DNbybgb8SIa9kegS_Za38mFbfoLEBf-AKqQ710?purpose=inline)

**MDN Web Docs**

Learn HTTP, browsers, HTML, CSS, JavaScript, and web fundamentals.

[MDN learning resources](https://developer.mozilla.org/en-US/docs/Learn_web_development?utm_source=chatgpt.com)

[nilbuild/developer-roadmap - GitHub热门项目详情](https://images.openai.com/static-rsc-4/hi8l0joGlkEuGZqP4UhA8L7xlZcTuLQXyXIWf30eHn1sTtg7J3jwsd29aLRdOi5qbBBWimVjQhTf4_3C0EYLshFo_YAXxoXYEzYxEz3TuuFgirltB9iqFrXg6gLA54DG9knvliwImyl1LZiJ_Ywaz0WP-VNVnOR-pxt0topVApU?purpose=inline)

**roadmap.sh**

Visual learning paths for backend, DevOps, Linux, Docker, and networking.

[Explore roadmaps](https://roadmap.sh/?utm_source=chatgpt.com)

[Computer Networking: A Top-Down Approach (8th Edition) James F. Kurose and Keith Ross |  9781292405469](https://images.openai.com/static-rsc-4/FlMtfZ2qcU0HPFaQQso1S2TPPtqYLnzmiMPgHFsYtkC_Yqr23VTyu5HyJNKrvS6edvGrha9p6frvGSlTmbXb7UlfqsaxVP_nw_1riXo1rSVWTipqu_CjU0BMDR00anZIEBpsDmmySuLRZwyxP8uWTAXa7z2bzrGr9707l065sKM?purpose=inline)

**Computer Networking: A Top-Down Approach**

A textbook for understanding how networks and internet communication work.

[Book resources](https://gaia.cs.umass.edu/kurose_ross/index.php?utm_source=chatgpt.com)

# **17. Test your understanding**

Before moving to advanced topics, see whether you can answer these questions.

**Beginner infrastructure quiz**

0 / 6 answered

**1. What is a server?**

A special programming language

A computer providing services to other computers

A database table

**2. What does DNS do?**

Encrypts passwords

Translates domain names into IP addresses

Stores website files

**3. What is a Docker image?**

A screenshot of a container

A template used to create containers

A complete physical server

**4. What is the purpose of a Docker volume?**

Increase CPU speed

Persist data beyond a container's lifecycle

Encrypt HTTP requests

**5. What does Nginx commonly do?**

Routes HTTP requests to backend services

Compiles Python code

Replaces PostgreSQL

**6. Why should PostgreSQL not normally be exposed publicly?**

It cannot communicate over networks

It should be accessible only to authorized application services

It only works on Windows
