
# Atividade Docker - Computação em Nuvem

Projeto acadêmico desenvolvido para a atividade de Computação em Nuvem do Centro Universitário Senac, utilizando Docker em uma máquina virtual Linux hospedada na AWS.

## Identificação do aluno

- **Nome:** Murilo Silva Dantas
- **Curso:** Análise e Desenvolvimento de Sistemas (ADS)
- **Turma:** 3B - Noturno
- **Instituição:** Centro Universitário Senac
- **E-mail institucional:** murilo.sdantas@senacsp.edu.br

## Sobre o projeto

O objetivo desta atividade é configurar um servidor web utilizando Docker em uma máquina virtual Linux na nuvem.

O servidor utiliza o NGINX dentro de um contêiner Docker para disponibilizar uma página HTML publicamente pela internet.

A página apresenta os dados de identificação do aluno e uma captura de tela do ambiente de infraestrutura da AWS.

## Tecnologias utilizadas

- **AWS EC2:** máquina virtual hospedada na nuvem.
- **Amazon Linux 2023:** sistema operacional da máquina virtual.
- **Docker:** plataforma utilizada para executar o contêiner.
- **NGINX:** servidor web utilizado para disponibilizar a página.
- **HTML5:** estrutura do site.
- **CSS3:** estilização da página.

## Infraestrutura AWS

- **Provedor:** Amazon Web Services (AWS)
- **Serviço:** Amazon EC2
- **Sistema operacional:** Amazon Linux 2023
- **Endereço IPv4 público:** 184.198.135.134
- **Protocolo de acesso:** HTTP
- **Porta liberada:** 80 (TCP)

## Estrutura do projeto

```text
atividade-docker-senac/
│
├── README.md
│
└── atividade-docker-senac.html
```

## Configuração do Docker

O Docker foi instalado na máquina virtual Amazon Linux 2023.

Comandos utilizados na instalação:

```bash
sudo dnf update -y

sudo dnf install -y docker

sudo systemctl start docker

sudo systemctl enable docker
```

Para verificar a instalação:

```bash
sudo docker --version
```

Para testar o funcionamento:

```bash
sudo docker run hello-world
```

## Contêiner NGINX

O projeto utiliza a imagem oficial do NGINX disponível no Docker Hub.

O contêiner é executado com o nome `site-senac`, disponibilizando o servidor web pela porta 80.

Comando utilizado:

```bash
sudo docker run -d \
--name site-senac \
-p 80:80 \
-v "$HOME/site-docker":/usr/share/nginx/html:ro \
--restart unless-stopped \
nginx:latest
```

Para verificar os contêineres em execução:

```bash
sudo docker ps
```

## Acesso ao site

**Endereço público da aplicação:**

http://184.198.135.134

O acesso é realizado pelo navegador utilizando o protocolo HTTP e a porta 80.

## Imagem da infraestrutura AWS

Captura de tela utilizada na página HTML para identificar o ambiente de computação em nuvem:

![Captura de tela da infraestrutura AWS](https://raw-scarlet-rmru9nua.edgeone.dev/file.png)

## Objetivo acadêmico

Demonstrar a utilização de infraestrutura em nuvem, configuração de uma máquina virtual Linux, instalação do Docker, execução de um servidor web NGINX e publicação de uma página HTML com acesso público.

---

**Murilo Silva Dantas**  
Análise e Desenvolvimento de Sistemas (ADS)  
Centro Universitário Senac  
Turma 3B - Noturno  
2026
