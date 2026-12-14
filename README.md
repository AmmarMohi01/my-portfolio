# Ammar Mohiuddin — Engineering Portfolio

A responsive, accessible personal engineering portfolio focused on software engineering, AI systems, cloud and cybersecurity.

## View the portfolio

The standalone site is in [index.html](index.html), with an identical copy in [docs/index.html](docs/index.html). It has no JavaScript, external fonts, image downloads or backend dependencies. Open either file locally. GitHub Pages is configured to publish from the repository root; the existing custom domain settings are preserved. Check the Pages deployment for the live URL.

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

The original site fragments and assets remain in Git history and in the source tree for reference; the new page is intentionally self-contained. CI builds and checks the Java routes and verifies all three HTML copies remain identical. See the Actions tab for current results.
