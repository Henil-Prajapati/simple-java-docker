# Simple Java Docker Project

This project demonstrates how to containerize a simple Java application using Docker.

## Features
- Minimal Java application (Hello World)
- Dockerfile for easy containerization
- Step-by-step instructions for building and running the container

## Prerequisites
- Java (JDK 8 or higher)
- Docker installed

## Project Structure
```
├── Dockerfile
├── README.md
└── src
	└── Main.java
```

## Usage

### 1. Build the Java Application

```sh
javac src/Main.java
```

### 2. Build the Docker Image

```sh
docker build -t simple-java-app .
```

### 3. Run the Docker Container

```sh
docker run --rm simple-java-app
```

## Dockerfile Overview
This Dockerfile compiles and runs the Java application inside a lightweight container.

## Main.java Overview
A simple Java program that prints "Hello, World!" to the console.

## License
This project is licensed under the MIT License.

## Author
Henil Prajapati
