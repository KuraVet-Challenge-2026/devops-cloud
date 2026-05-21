# ☁️ Kuravet - DevOps & Cloud Computing

Este repositório contém a infraestrutura como código e as instruções de deploy do backend do projeto **Kuravet**.

A solução consiste em uma API Spring Boot e um banco de dados Oracle, orquestrados via Docker em uma Máquina Virtual na nuvem Azure.

A arquitetura foi projetada com foco em alta eficiência de custos para testes acadêmicos, utilizando recursos na região `canadacentral` e dimensionamento `Standard_B1s`, compondo um ambiente efêmero (criado e destruído sob demanda).

---

# 👥 Equipe (Turma 2TDSPO)

- Pedro Henrique Luiz Alves Duarte - RM563405
- Guilherme Macedo Martins - RM 562396
- Henrique Martins - RM 563620

Turma: 2TDSPO

---

# 🛠️ Tecnologias e Ferramentas

- **Cloud Provider:** Microsoft Azure (Azure CLI)
- **Orquestração:** Docker & Docker Compose
- **Backend:** Java 17, Spring Boot
- **Banco de Dados:** Oracle DB
- **Rede:** Configuração de regras NSG (Network Security Group) para redirecionamento de tráfego HTTP e SSH

---

# 🏗️ Desenho da Arquitetura

A infraestrutura utiliza um modelo de contêineres hospedados em uma única VM Linux (Ubuntu 22.04).

Para garantir o acesso em redes com restrições severas de firewall (bloqueio de portas padrão), implementamos um bypass de rede:

- O tráfego SSH foi redirecionado da porta `22` para a porta `443`
- O tráfego da API Spring Boot foi mapeado da porta `8080` para a porta `80` (HTTP padrão)

> *(Consulte o arquivo de desenho de arquitetura anexado na entrega final em PDF para a visualização macro do fluxo.)*

---

# 🚀 Como reproduzir o ambiente (Deploy)

Os comandos abaixo descrevem o fluxo exato executado para provisionar e subir a aplicação na nuvem.

---

# 1️⃣ Provisionamento da Infraestrutura (Azure CLI)

Criação do grupo de recursos e da máquina virtual com parâmetros econômicos:

```bash
az group create --name rg-kuravet-devops --location canadacentral

az vm create \
  --resource-group rg-kuravet-devops \
  --name vm-kuravet-app \
  --image Ubuntu2204 \
  --admin-username azureuser \
  --admin-password "SuaSenhaAqui" \
  --size Standard_B1s
```

---

# 2️⃣ Configuração de Rede e Liberação de Portas

Liberação das portas essenciais e injeção de script para alteração do daemon SSH:

```bash
az vm open-port \
  --resource-group rg-kuravet-devops \
  --name vm-kuravet-app \
  --port 80 \
  --priority 1010

az vm open-port \
  --resource-group rg-kuravet-devops \
  --name vm-kuravet-app \
  --port 443 \
  --priority 1020

az vm run-command invoke \
  --resource-group rg-kuravet-devops \
  --name vm-kuravet-app \
  --command-id RunShellScript \
  --scripts "echo 'Port 443' | sudo tee -a /etc/ssh/sshd_config && sudo systemctl restart ssh"
```

---

# 3️⃣ Upload e Execução dos Contêineres

Envio dos arquivos compilados e arquivos de configuração do Docker via protocolo SCP na nova porta, seguido da construção das imagens.

## Upload dos arquivos

```bash
scp -P 443 Dockerfile docker-compose.yml target/*.jar azureuser@<IP_PUBLICO>:~
```

## Acesso à VM

```bash
ssh -p 443 azureuser@<IP_PUBLICO>
```

## Build e execução em background

```bash
docker-compose up -d --build
```

---

# 🧪 Testes de Persistência

Com a aplicação em execução, as requisições para a API devem ser feitas diretamente pela porta `80`.

## Exemplo de endpoint para validação do CRUD e persistência no banco Oracle

```http
http://<IP_PUBLICO>/tutores
```

---

# 🧹 Descomissionamento

Como o ambiente é projetado para ser efêmero e não gerar custos ociosos, todos os recursos são destruídos com um único comando ao final dos testes.

```bash
az group delete --name rg-kuravet-devops --yes
```

---

# 📹 Demonstração em Vídeo

A demonstração prática da execução dos scripts, deploy com Docker e validação da persistência dos dados no banco Oracle pode ser assistida no link abaixo:

```md
[COLE O LINK DO VÍDEO DO YOUTUBE AQUI]
```

---

# 📌 Objetivo Acadêmico

Este README atende aos critérios da disciplina ao documentar:

- Provisionamento de infraestrutura em nuvem
- Deploy automatizado com Docker
- Configuração de rede e segurança
- Persistência de dados em banco Oracle
- Estratégias de redução de custo em ambientes acadêmicos
- Arquitetura efêmera baseada em DevOps e Cloud Computing

---

# ☁️ Kuravet DevOps

### Infraestrutura em nuvem moderna, automatizada e otimizada para ambientes acadêmicos.
