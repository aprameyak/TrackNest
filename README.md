# TrackNest

A REST API for managing users and their music tracks.

## Overview

TrackNest is a Spring Boot service with full CRUD endpoints for users and tracks. It models the relationship between them with JPA, stores data in PostgreSQL and ships as a Docker image deployed to Render.

## Features

- CRUD endpoints for `User` and `Track`
- `@OneToMany` and `@ManyToOne` relationships with cascade delete and orphan removal
- PostgreSQL through Spring Data JPA and Hibernate, with H2 available for local testing
- Controller, service and repository layers
- Jackson annotations that prevent JSON serialization cycles
- Docker image for local and cloud environments

## Tech Stack

- **Language:** Java 17
- **Framework:** Spring Boot 3.5, Spring Data JPA, Hibernate
- **Database:** PostgreSQL
- **Tools:** Maven, Docker, Render

## Architecture

A layered Spring Boot app under `com.example.demo`: `controller` (`UserController`, `TrackController`), `service`, `repository` and `model`. Database settings live in `src/main/resources/application.properties`, and the `Dockerfile` builds the app with Maven and runs the packaged jar.

## Getting Started

### Prerequisites

- JDK 17
- Maven (or the included `mvnw`)
- A PostgreSQL database
- Docker (optional)

### Installation

```sh
git clone https://github.com/aprameyak/TrackNest.git
cd TrackNest
./mvnw clean package
```

### Usage

Configure the datasource in `application.properties`, then run:

```sh
./mvnw spring-boot:run
```

Or build the image with `docker build -t tracknest .`.

Live API: https://tracknest-i73t.onrender.com

## License

MIT. See [LICENSE](LICENSE).
