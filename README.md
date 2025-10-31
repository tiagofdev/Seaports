# Multithreading Seaports Concurrency

## 1. 📘 Overview / Introduction

### 🎯 Purpose
This project simulates a multithreaded environment where ships arrive at seaports and compete for limited resources (workers and docks). Each ship has a set of jobs that must be executed by skilled workers, and synchronization mechanisms ensure orderly and conflict-free execution.

Originally designed as a graduation project using Java Swing for GUI, this version adapts the concept to modern web frameworks for broader accessibility and scalability.

### 🏗️ System Architecture
The system is divided into two main components:
- **Frontend (Angular + Bootstrap)**: Provides a user interface to visualize ship activity, job progress, and control job execution (pause/cancel).
- **Backend (Spring Boot)**: Handles thread management, job execution, synchronization, and data modeling.

**Core Concepts**:
- Ships arrive at ports and request docking.
- Each ship has jobs requiring specific worker skills.
- Jobs are executed as threads, but only one job per ship runs at a time.
- Synchronization ensures that docks and workers are not over-allocated.

---
![img.png](images/img01.png)
![img.png](images/img02.png)
![img.png](images/img03.png)

Simulation in Progress
![img.png](images/img05.png)
![img.png](images/img06.png)

UML
![uml.jpg](images/uml.jpg)
Job Class
![code256.jpg](images/code256.jpg)

---

## 2. 🚀 Getting Started

### 🔧 Dependencies and Prerequisites

| Component     | Required Version |
|---------------|------------------|
| Java          | 21               |
| Maven         | 3.9              |
| Node.js       | 18               |
| npm           | 10               |
| Angular CLI   | 16               |

### 🖥️ Environment Setup

- **IDE Recommendations**:
  - Backend: IntelliJ IDEA or Eclipse
  - Frontend: Visual Studio Code

- **OS Compatibility**:
  - Windows 10/11
  - macOS Monterey or later
  - Linux (Ubuntu 20.04+)

### 📦 Setting up your project

#### Backend (Spring Boot)


```bash
cd springboot-folder
mvn clean install
mvn package
mvn spring-boot:run
```

#### Frontend (Angular)
```bash
cd angular-folder
npm install
ng build --prod
ng serve
```

Visit http://localhost:4200 to access the app.

## SeaportAngular

This project was generated with [Angular CLI](https://github.com/angular/angular-cli) version 16.2.0.

## Development server

Run `ng serve` for a dev server. Navigate to `http://localhost:4200/`. The application will automatically reload if you change any of the source files.

## Code scaffolding

Run `ng generate component component-name` to generate a new component. You can also use `ng generate directive|pipe|service|class|guard|interface|enum|module`.

## Build

Run `ng build` to build the project. The build artifacts will be stored in the `dist/` directory.

## Running unit tests

Run `ng test` to execute the unit tests via [Karma](https://karma-runner.github.io).

## Running end-to-end tests

Run `ng e2e` to execute the end-to-end tests via a platform of your choice. To use this command, you need to first add a package that implements end-to-end testing capabilities.

## Further help

To get more help on the Angular CLI use `ng help` or go check out the [Angular CLI Overview and Command Reference](https://angular.io/cli) page.
