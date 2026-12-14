# Ammar Mohiuddin — Engineering Portfolio

A responsive, accessible personal engineering portfolio focused on software engineering, AI systems, cloud and cybersecurity.

## View the portfolio

The standalone site is in [index.html](index.html), with an identical copy in [docs/index.html](docs/index.html). It has no JavaScript, external fonts, image downloads or backend dependencies. Open either file locally. GitHub Pages is configured to publish from the repository root; the existing custom domain settings are preserved. Check the Pages deployment for the live URL.

The same page is also served by the Spring Boot application.

## Completed graduate team projects — Fall 2026

| Project | Technologies | Evidence |
|---|---|---|
| CryptoZombies NFT Arena (CPSC 559) | Solidity, Web3.js, MetaMask, Truffle, Ganache | [Team source](https://github.com/LiamDwane/559-blockchain-midterm) · [My merged PR #2](https://github.com/LiamDwane/559-blockchain-midterm/pull/2) |
| EvacPlan-CSUF (Knowledge Representation and Reasoning) | Python, PDDL, Fast Downward, VAL, Streamlit | [My fork](https://github.com/AmmarMohi01/emergencyevacuation) · [Team source](https://github.com/abdmuqeet-dev/EmergencyEvacuation) |

Both projects were completed and presented for graduate coursework. CryptoZombies includes my verified wallet and marketplace contribution. EvacPlan is a collaborative educational simulation, with team membership credited in its original README.

**Live portfolio:** https://ammar-mohiuddin-portfolio.vercel.app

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

## Research and manuscripts

The [research section](https://ammar-mohiuddin-portfolio.vercel.app/#research) distinguishes completed academic manuscripts from ongoing research. It includes the graduate wireless networks literature review, the undergraduate multi-agent cloud-security manuscript, phishing detection, wearable gait technology, and educational AI research. No unverified DOI or publication claim is included; full texts remain private pending author and institutional permission.
