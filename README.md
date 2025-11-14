# Java Maven Spring Boot - Docker Version

## Windows
```
docker build -t java_app .
docker run -d -p 8080:8080 --name java_container java_app
```

## Linux
```
cd /home/student/java_lab14
docker build -t java_app .
docker run -d -p 8080:8080 --name java_container java_app
```

Open browser:
http://localhost:8080
