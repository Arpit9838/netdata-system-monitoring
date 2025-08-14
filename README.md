## Objective
Install Netdata and visualize system and application performance metrics.

---

## Tools Used
- Netdata (free, open-source monitoring tool)
- Docker

---

## Steps

### 1️⃣ Install Docker
If Docker is not installed:

Windows:  
- Install Docker Desktop
- Enable WSL2 backend in settings

Linux:  

sudo apt update
sudo apt install docker.io -y
sudo systemctl start docker
sudo systemctl enable docker
2️⃣ Run Netdata Container

docker run -d --name=netdata \ -p 19999:19999 \ --cap-add=SYS_PTRACE \ --security-opt=apparmor=unconfined \ netdata/netdata
Explanation:
-d → Detached mode

--name=netdata → Container name

-p 19999:19999 → Maps Netdata port

--cap-add=SYS_PTRACE → Enables debugging tools

--security-opt=apparmor=unconfined → Disables AppArmor restrictions

3️⃣ Access Netdata Dashboard
Open your browser and go to:

http://localhost:19999


4️⃣ Monitor System Resources
From the Netdata dashboard, you can view:

System Overview (CPU, Memory, Disk)

CPU usage (per-core utilization)

Memory (RAM, Swap usage)

Disks (Read/Write statistics)

Docker Containers (if enabled)

5️⃣ Explore Alerts and Logs
Check container logs:
docker logs netdata

6️⃣ Stop and Remove Netdata 

docker stop netdata
docker rm netdata