# Run app using Dockerfile

## Prerequisites
* Linux:
1. Docker Engine
2. Git
* Windows:
1. WSL2
2. Docker Engine
3. Git

## Instruction
1. Clone repository
```
git clone https://github.com/asesorov/Driver-Attention-Monitor.git
```
2. Build Docker image
```
docker build --pull --rm -f "Driver-Attention-Monitor/Dockerfile" -t dam:latest "Driver-Attention-Monitor"
```
3. Run container
```
docker run --rm -d -p 8501:8501/tcp dam:latest
```
4. Open URL: http://localhost:8501 or http://192.168.1.198:8501
