# Ammar Mohiuddin — Engineering Portfolio

A responsive, accessible personal engineering portfolio focused on software engineering, AI systems, cloud and cybersecurity.

## View the portfolio

The standalone site is in [docs/index.html](docs/index.html). It has no JavaScript, external fonts, image downloads or backend dependencies. To view locally, open that file in a browser. GitHub Pages can serve main /docs after it is enabled in the repository settings.

The same page is also served by the Spring Boot application.

## Run the Java application

Requires Java 17+ and the included Gradle wrapper. Maven is an alternative.

```sh
./gradlew bootRun
```

On Windows use `gradlew.bat bootRun`. Visit http://localhost:8080/ (or the configured port).

```sh
./gradlew test
```

## Routes

- `/` and `/home`: portfolio page
- `/health`: basic application health response

## Project content

Public source links point to existing repositories. The team capstone and graduate research are described without exposing private source, student identifiers or unpublished research. Learning examples retain their upstream attribution.

The original site fragments and assets remain in Git history and in the source tree for reference; the new page is intentionally self-contained. Build and live Pages deployment have not been verified in this revision.
