<div align="center">

  <img src="assets/icon-app.png" alt="App Name Logo" width="120"/>

  # Mercadoco Application
  ### Mercadoco is a fullstack Android application that acts as an ecosystem for Colombian users: it stores electronic invoices, compares product prices across grocery stores, and allows expenses to be shared with family and friends.

TODO: 1- agregar el link de la app en playstore dentro de este header
2- agregar el link al app en playstore en el quickshowcase

  [![Google Play](https://img.shields.io/badge/Google_Play-Download-brightgreen?logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=your.app.id)
  ![Python](https://img.shields.io/badge/Python-Flask-3776AB?logo=python&logoColor=white)
  ![Java](https://img.shields.io/badge/Java-Spring_Boot-6DB33F?logo=springboot&logoColor=white)
  ![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?logo=mysql&logoColor=white)
  ![OCI](https://img.shields.io/badge/Cloud-Oracle_Cloud-F80000?logo=oracle&logoColor=white)
  ![CI/CD](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

</div>

<div align="center">

## 🎥 Quick Showcase

<img src="assets/demo.gif" alt="Mercadoco app demo" width="280"/>

*Quick look  — [Download he app for a full wlakthrough →](https://)*

## 💡 The Problem

</div>
<div align="left">
Keeping track of household grocery spending in Colombia usually means juggling
paper receipts, XML files from *facturación electrónica*, and manual
math when adding costs with roommates or family. On top of that,
grocery prices vary significantly between stores, but comparing them
means physically checking multiple apps or websites — most people just
don't bother, and end up overpaying.

<br>

**Mercadoco** brings all three problems into a single app: it centralizes
electronic invoices, surfaces price comparisons across grocery stores so
users can shop smarter, and makes adding shared expenses with family
or friends simple.

</div>

<div align="center">

## Arquitecture
</div>

<div align="center">
  <img src="assets/app-architecture.png" alt="Mercadoco architecture diagram" width="600"/>
</div>

The app follows a two-microservice architecture deployed on an Oracle Cloud
Infrastructure (OCI) VM, split across public and private subnets for
security. The **Flask service** handles all public-facing requests and
analytics, while the **Spring Boot service** owns transactional logic,
communicates with MySQL and handle external interaction with Google Maps and Gemini — the database itself is never exposed outside the
private subnet, althought it can be access throught Bastion Host.

Administrative access is restricted to a bastion host (SSH only), and
database backups run nightly via cron, dumping to OCI Object Storage.
Deployments for both services are automated through a GitHub Actions
CI/CD pipeline.



