---
layout: page
title: "Day 7: Docker Hub, Pushing Your Image To The World"
permalink: /day7-task-submission/
---

# Day 7 — Task  Submission

## Answer in Your Own Words

* **What is Docker Hub?**
  Docker Hub is Docker's official cloud-based container registry where container images are stored, shared, and downloaded. Alongside official base images (such as `python:3.11-slim` and `mysql:8.0`), it hosts public and private repositories—such as my `milka2024/my-python-app` repository—where developers publish and distribute container images.

* **What is the difference between `docker push` and `docker pull`?**
  `docker push` uploads a local container image (along with its layers and manifest) from your machine to a remote registry like Docker Hub so others or servers can access it. `docker pull` downloads a container image from a remote registry onto your local machine or server so you can run containers from it.

* **What are image layers?**
  Image layers are stacked, read-only filesystem snapshots created by instructions in a `Dockerfile` (such as `FROM`, `COPY`, and `RUN`), where each layer captures only the files added, modified, or deleted at that step. Because layers are content-addressed, cached, and reused across builds and repositories, Docker does not have to rebuild or re-upload unchanged layers every time.

* **What is the purpose of image tags?**
  Image tags are human-readable labels after a colon (such as `:latest` or `:v1.0`) that point to a specific image version, release, or variant within a repository. Rather than relying solely on a moving `:latest` tag that gets overwritten as new builds are pushed, explicit version tags like `:v1.0` make deployments predictable, simplify rollbacks if a newer release causes issues, and clarify which version is running.

* **What is the difference between `build:` and `image:` in Compose?**
  In a Compose file, `build:` tells Docker Compose to build an image locally from a `Dockerfile` and build context, whereas `image:` tells Compose to use a specified image—pulling it from a registry like Docker Hub if it is not already available locally. Switching `web` from `build: .` to `image: milka2024/my-python-app:v1.0` let Compose pull the published image directly from Docker Hub.

* **Why is Docker Hub useful when deploying applications?**
  Docker Hub provides a centralized registry for storing and distributing packaged container images so target servers or teammates can pull and run the exact same application environment reliably without needing raw source code, a `Dockerfile`, or manual dependency installation on the host.

## Provide Screenshots

* **Your Docker Hub profile**
  <img width="1843" height="581" alt="image" src="https://github.com/user-attachments/assets/1cd89735-4f60-4d5e-bf0e-a10ed4d8ea79" />


* **Your published image repository**
 <img width="1843" height="886" alt="image" src="https://github.com/user-attachments/assets/0790ff23-4ecb-4cb2-b4ec-32751c0950f6" />


* **Successful image build**
<img width="1843" height="633" alt="image" src="https://github.com/user-attachments/assets/6228f4d9-2e75-4374-b708-6e037b6a78b3" />


* **Successful image push**
 <img width="1244" height="483" alt="image" src="https://github.com/user-attachments/assets/155025d1-332e-483a-b300-b0a014378c5f" />

* **Image tags (`latest` and `v1.0`)**
  <img width="1810" height="978" alt="image" src="https://github.com/user-attachments/assets/6f7248b1-8467-4d16-a9d9-5e640cfdfab6" />


* **Image pulled from Docker Hub**
<img width="1418" height="271" alt="image" src="https://github.com/user-attachments/assets/b70bd720-069b-454e-aaa5-121587eea603" />


* **Both Compose containers running**
<img width="1857" height="382" alt="image" src="https://github.com/user-attachments/assets/62ac15a0-2bf8-42ba-8617-99bd39d296cc" />


* **Your application working in the browser **
  <img width="1857" height="234" alt="image" src="https://github.com/user-attachments/assets/50927755-511b-4695-a0d5-f0a858082c82" />
  <img width="1857" height="234" alt="image" src="https://github.com/user-attachments/assets/e10b0b49-049e-4037-81c8-f595e189b004" />

