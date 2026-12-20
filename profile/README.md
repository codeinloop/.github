# Code in Loop

Código dos artigos, vídeos e palestras do [Code in Loop](https://codeinloop.com.br), e as ferramentas que saem deles. Programação, DevOps e homelab, feito em Brasília.

[Blog](https://codeinloop.com.br) · [YouTube](https://www.youtube.com/@codeinloopbr) · [GitLab](https://gitlab.com/codeinloop)

> [!NOTE]
> A maioria dos repositórios daqui é espelho do [GitLab](https://gitlab.com/codeinloop), onde o código é mantido e as pipelines rodam. Para abrir issue ou merge request, use o projeto no GitLab: o link está no campo "Website" de cada repositório.

## Destaque

**[Talk in Loop](https://github.com/codeinloop/talkinloop)**: slides que a plateia acompanha pelo celular, com reações ao vivo, enquetes e links, e o controle da apresentação no seu telefone. Roda no seu computador com um comando. Nasceu para a palestra do DevOpsDays Brasília 2026. [Site](https://talkinloop.codeinloop.com.br)

## Curso: Pipelines no GitLab, do zero ao deploy

GitLab CI/CD do primeiro `.gitlab-ci.yml` até a pipeline do merge request à produção. [Playlist no YouTube](https://www.youtube.com/playlist?list=PLK0fVySRgvBnhMsFpWc74QJEMK4wNJ0U-)

| Aula | Vídeo | Código |
|---|---|---|
| 1. Sua primeira automação | [assistir](https://www.youtube.com/watch?v=TBlBnlIEzBk&list=PLK0fVySRgvBnhMsFpWc74QJEMK4wNJ0U-) | [pipelines-no-gitlab-aula1](https://github.com/codeinloop/pipelines-no-gitlab-aula1) |
| 2. Variáveis: escopos, segredos e sobrescrita | [assistir](https://www.youtube.com/watch?v=T90kV3Pyfh4&list=PLK0fVySRgvBnhMsFpWc74QJEMK4wNJ0U-) | [pipelines-no-gitlab-aula2](https://github.com/codeinloop/pipelines-no-gitlab-aula2) |
| 3. Artefatos entre jobs | [assistir](https://www.youtube.com/watch?v=II8suPF8GGQ&list=PLK0fVySRgvBnhMsFpWc74QJEMK4wNJ0U-) | [pipelines-no-gitlab-aula3](https://github.com/codeinloop/pipelines-no-gitlab-aula3) |
| 4. Cache | [assistir](https://www.youtube.com/watch?v=FtX-fY6WjX8&list=PLK0fVySRgvBnhMsFpWc74QJEMK4wNJ0U-) | [pipelines-no-gitlab-aula4](https://github.com/codeinloop/pipelines-no-gitlab-aula4) |
| 5. Pipeline completa do merge request até produção | [assistir](https://www.youtube.com/watch?v=Opbzz1TboS8&list=PLK0fVySRgvBnhMsFpWc74QJEMK4wNJ0U-) | [pipelines-no-gitlab-aula5](https://github.com/codeinloop/pipelines-no-gitlab-aula5) |

## Ferramentas

**GitLab Runner na Magalu Cloud**

- [fleeting-plugin-magalucloud](https://github.com/codeinloop/fleeting-plugin-magalucloud): plugin do GitLab Runner para autoscaling com VMs da Magalu Cloud.
- [magalu-runner-images](https://github.com/codeinloop/magalu-runner-images): imagens de worker para o plugin acima (Ubuntu com Docker, em QCOW2).
- [docker-magalucloud-cli](https://github.com/codeinloop/docker-magalucloud-cli): CLI da Magalu Cloud em uma imagem Docker.

**CI/CD e qualidade**

- [docker-sonarqube-ce](https://github.com/codeinloop/docker-sonarqube-ce): SonarQube Community com plugin de branches, PostgreSQL e MCP Server.
- [gitlab-ci-maven](https://github.com/codeinloop/gitlab-ci-maven): componente de CI/CD do GitLab para build de projetos Java com Maven.
- [k8s-kubetools](https://github.com/codeinloop/k8s-kubetools): imagem com kubectl, helm, git e JDK 21 para projetos Java em Kubernetes.
- [asdf-installer](https://github.com/codeinloop/asdf-installer): instala a versão mais recente do asdf, com checagem de checksum.

**Vídeo**

- [video-editor-workflow](https://github.com/codeinloop/video-editor-workflow): edição de vídeo com Claude Code, WhisperX e HyperFrames, com timeline para o editor e shorts 9:16.

**Hardware**

- [hack-camera-mjsxj05cm](https://github.com/codeinloop/hack-camera-mjsxj05cm): câmera Xiaomi MJSXJ05CM sem a nuvem da Xiaomi, via UART: backup da flash, telnet e RTSP na rede local e uma API HTTP em Rust. Guia em português e inglês.

## Exemplos

**Homelab e self-hosting**

- [pihole-homelab](https://github.com/codeinloop/pihole-homelab): Pi-hole com Docker Compose para bloquear anúncios e rastreadores na rede de casa.
- [keycloak-docker](https://github.com/codeinloop/keycloak-docker): Keycloak com Docker Compose atrás de proxy HTTPS.
- [monitoramento-grafana-promettheus](https://github.com/codeinloop/monitoramento-grafana-promettheus): monitoramento com Grafana e Prometheus via Docker.
- [exemplo-dokploy](https://github.com/codeinloop/exemplo-dokploy): lista de tarefas em tempo real (Next.js, Postgres, Redis) usando os recursos nativos do Dokploy.
- [imapsync](https://github.com/codeinloop/imapsync): migração de e-mails entre provedores.

**Sites e documentação**

- [hugo-gitlab-pages](https://github.com/codeinloop/hugo-gitlab-pages): blog com Hugo no GitLab Pages.
- [fumadocs-gitlab-pages](https://github.com/codeinloop/fumadocs-gitlab-pages): documentação com Fumadocs exportada como site estático.

**Desenvolvimento e cloud**

- [quarkus-todo-crud-rest](https://github.com/codeinloop/quarkus-todo-crud-rest): API REST de tarefas com Quarkus.
- [wordpress-developer-docker](https://github.com/codeinloop/wordpress-developer-docker): ambiente local de desenvolvimento WordPress com Docker.
- [crossplane-azure-aks](https://github.com/codeinloop/crossplane-azure-aks): cluster AKS na Azure criado com Crossplane.

**Palestras**

- [demo-golden-path](https://github.com/codeinloop/demo-golden-path): demo de "Seu agente também precisa de um Golden Path" (DevOpsDays Brasília 2026), com Claude Code, MCP, RBAC, Kyverno e aprovação humana.
