# Azure Container Apps Deployment and Rollback Lab

![Azure Container Apps Deployment and Rollback Lab](./Azure_Container_Apps_Preview.png)

![ Microsoft Azure ](https://img.shields.io/badge/Microsoft%20Azure-0078D4) ![ Containers ](https://img.shields.io/badge/Containers-2496ED) ![ NGINX ](https://img.shields.io/badge/NGINX-009639) ![ Rollback ](https://img.shields.io/badge/Rollback-5C2D91)

## Project Objectives

I wanted to preview a new revision, switch production traffic to it, roll back to the original revision, and verify request handling and scale-to-zero behavior.

## Architecture Diagram

```mermaid
flowchart LR
    Browser -->|Main URL| Ingress[Container Apps ingress]
    Browser -->|Preview URL| NGINX[NGINX revision]
    Ingress -->|100% after rollback| Hello[Hello World revision]
    Ingress -.->|0% after rollback| NGINX
```

## Related Azure projects

- [Sydney and Victoria Azure Infrastructure Lab](https://github.com/johnty980/azure-sydney-victoria-branch-lab)
- [Family Trip Budget on Azure](https://github.com/johnty980/azure-family-trip-budget)

## Project Overview


I built this lab to practise releasing a new version of an app in Azure. My goal was to test the new version first, give it the main application traffic when it was ready, and see how I could restore the original version if I needed to roll back.

I deployed Microsoft's Hello World image first, then added NGINX as a second revision of the same app. I used two different welcome pages so I could tell which revision was answering when I opened the app in my browser.

## What I set up

I created one Azure Container App on the Consumption profile in Australia East. I enabled **Multiple** revision mode so both versions could stay available while I changed where the main URL sent traffic. The NGINX revision had a separate preview URL, which let me open it while the main URL still served Hello World.

```mermaid
flowchart LR
  Main["Main HTTPS URL"] --> Traffic["Traffic weights"]
  Preview["Preview HTTPS URL"] --> Nginx["NGINX revision"]
  Traffic --> Hello["Hello World revision"]
  Traffic --> Nginx
```

| Component | Configuration |
| --- | --- |
| Resource group | `rg-aca-portfolio-lab` |
| Container Apps environment | `cae-portfolio-lab` in Australia East |
| App | `ca-portfolio-lab`, Consumption profile |
| Hello World image | `mcr.microsoft.com/k8se/quickstart:latest` |
| NGINX image | `docker.io/library/nginx:stable-alpine` |
| Ingress | Public HTTPS with container target port 80 |

## How I tested it

### 1. Preview the new revision

I opened the main URL and confirmed that the Hello World page loaded. Then I deployed NGINX and opened its preview URL. The main URL still sent 100% of its traffic to Hello World, so I could check the NGINX welcome page before changing what visitors would see.

[Initial deployment](docs/screenshots/01-deployment.png) · [Hello World page](docs/screenshots/02-https.png) · [Traffic before cutover](docs/screenshots/supporting/revisions-before-cutover.png) · [NGINX preview](docs/screenshots/03-preview.png)

### 2. Switch traffic and roll back

I changed the traffic weights to send 100% to NGINX. When I reloaded the main URL, I saw the NGINX welcome page. I then sent 100% back to Hello World and reloaded the same URL. The original page returned. This showed me that I could roll back by changing the traffic weights in the portal.

[NGINX after cutover](docs/screenshots/04-cutover.png) · [Hello World after rollback](docs/screenshots/05-rollback.png) · [Restored traffic settings](docs/screenshots/07-wake-up.png)

### 3. Verify a request in the logs

I opened the application log stream for the NGINX revision and visited the preview page with `?labtest=2` in the URL. I used that query string to find my request in the stream. The log showed `GET /?labtest=2` with status `200`, which confirmed that NGINX received the request and served the page successfully.

[NGINX access log](docs/screenshots/06-logs.png)

### 4. Check scale-to-zero and wake-up

I stopped sending requests and waited until the Azure portal showed **0 replicas** for both revisions. Then I opened the main URL again. Hello World loaded, and the portal showed **1 running replica** for that revision. NGINX stayed at zero because I had left all main traffic on Hello World.

[Both revisions at zero](docs/screenshots/07-scale-to-zero.png) · [Hello World running again](docs/screenshots/07-wake-up.png)

## What I learned

The main URL gave me one place to check what a visitor would see throughout the release. The preview URL let me check NGINX before switching traffic, and the application log gave me a separate way to confirm that a request reached the revision I was testing.

I deleted the lab resource group after completing the tests, so the Azure demo URLs are retired. I kept the screenshots and my [Azure portal walkthrough](docs/PORTAL_WALKTHROUGH.md) to document the setup and results.
