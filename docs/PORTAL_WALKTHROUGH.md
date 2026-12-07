# Azure portal walkthrough

These are my notes from setting up and testing the two revisions in the Azure portal. I used V1 for Hello World and V2 for NGINX. The [README](../README.md) has my results and screenshots.

~~~mermaid
flowchart LR
  User["Browser or PowerShell"] -->|"HTTPS"| Ingress["Container Apps ingress"]
  subgraph Env["Consumption environment"]
    Ingress -->|"Port 80"| V1["V1 · Hello World"]
    Ingress -->|"Port 80"| V2["V2 · NGINX"]
  end
~~~

## 1. Prepare the lab

I signed in to the [Azure portal](https://portal.azure.com) and used a separate resource group so I could clean up this lab on its own. If I run this again on a subscription where the provider is missing, I can register **Microsoft.App** under **Subscriptions → Resource providers**.

| Setting | Value |
| --- | --- |
| Resource group | `rg-aca-portfolio-lab` |
| Region | Australia East |
| Container Apps environment | `cae-portfolio-lab` |
| Container app | `ca-portfolio-lab` |
| Workload profile | Consumption |
| Ingress | External, HTTP transport, port 80, insecure connections disabled |
| Replica range | 0–10 on Hello World, as shown in the portal |
| V1 image | `mcr.microsoft.com/k8se/quickstart:latest` |
| V2 image | `docker.io/library/nginx:stable-alpine` |

I used the Consumption profile. I kept the [Container Apps billing notes](https://learn.microsoft.com/azure/container-apps/billing) handy for checking how compute and logging are charged.

## 2. Create the environment and deploy V1

1. I opened **Container Apps → Create → Container App**, entered the app and resource group names, and chose **Container image**.
2. I created the Container Apps environment in Australia East with the Consumption profile.
3. On **Container**, I selected the Microsoft quickstart image. I used external ingress with target port **80** and left insecure connections disabled.
4. I selected **Review + create → Create**. After deployment I opened the app overview and found the Application URL. The revision details showed a minimum of **0** and a maximum of **10** replicas for Hello World.

## 3. Validate public HTTPS

I opened **Overview → Application URL** and saw the Microsoft Hello World page. I kept these optional PowerShell commands for checking the HTTPS status and HTTP redirect on a future run.

~~~powershell
$appUrl = 'https://REPLACE-WITH-YOUR-APP-HOST'
curl.exe -sS -o NUL -w "HTTPS status: %{http_code}\n" $appUrl
curl.exe -sS -D - -o NUL ($appUrl -replace '^https:', 'http:')
~~~

## 4. Create and preview V2

1. I opened **Revisions and replicas → Deployment mode** and chose **Multiple**. I kept the original Hello World revision at **100%** of main traffic.
2. I selected **Create new revision**, edited the container, chose **Docker Hub or other registries**, and set the image type to **Public**.
3. I replaced the original registry with `docker.io` and entered `library/nginx:stable-alpine` in **Image and tag**. I used the suffix `nginx-v2` and kept port **80**.
4. I deployed the revision, gave it the `preview` label, and opened its revision link. I saw **Welcome to nginx!** while Hello World kept **100%** of traffic on the main URL.

## 5. Switch traffic and roll back

I used the same main Application URL for both checks. After changing the percentages in **Revisions and replicas**, I clicked **Save** and reloaded the page.

| Stage | Hello World | NGINX | Page I saw |
| --- | --- | --- | --- |
| Before cutover | 100% | 0% | Hello World |
| Cutover | 0% | 100% | Welcome to nginx! |
| Rollback | 100% | 0% | Hello World |

## 6. Check logs and idle scaling

1. I went to **Monitoring → Log stream**, selected **Application**, and chose the NGINX revision and its replica. The menu item called **Console** opened a shell, so I used **Log stream** for the request test.
2. I opened the NGINX revision URL with `?labtest=2` and saw `GET /?labtest=2 HTTP/1.1` with status `200` in the logs.
3. I let both revisions go idle. In **Revisions and replicas**, both showed **Scaled to 0**. I opened the main Application URL, refreshed the portal view, and saw Hello World return to **Running** with one replica.

## 7. What I checked when the page or logs looked wrong

| What I saw | What helped |
| --- | --- |
| Hello World when I expected NGINX | I used the NGINX revision URL for preview and the main Application URL for traffic switching. |
| An older request with status `304` | I added a fresh query string to make the new request easy to spot in the logs. |
| Zero replicas when I wanted to view logs | I opened the revision URL first so the container could start, then selected its replica in Log stream. |

## 8. Clean up

I opened **Resource groups → rg-aca-portfolio-lab**, deleted the lab group, and confirmed it disappeared from the portal. The live endpoints were retired as part of cleanup.

## References

- [Portal deployment quickstart](https://learn.microsoft.com/en-us/azure/container-apps/quickstart-portal)
- [Revision management](https://learn.microsoft.com/en-us/azure/container-apps/revisions-manage) and [traffic splitting](https://learn.microsoft.com/en-us/azure/container-apps/traffic-splitting)
- [Scaling](https://learn.microsoft.com/en-us/azure/container-apps/scale-app) and [troubleshooting](https://learn.microsoft.com/en-us/azure/container-apps/troubleshooting)
- [Official NGINX image](https://hub.docker.com/_/nginx)
- [GitHub file upload](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository)
