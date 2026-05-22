# Infraestrutura como Código - Script de Provisionamento de um Servidor Web (Apache)

Este projeto consiste em um script de automação para o provisionamento de um servidor web Apache em um ambiente Linux (Ubuntu). O script automatiza todo o processo de atualização do sistema, instalação das ferramentas necessárias e implantação de uma aplicação web.

## Descrição do Projeto

O objetivo é criar uma infraestrutura de forma automatizada, garantindo agilidade e padronização no deploy de servidores web.

O script `provisionamento_servidor.sh` realiza as seguintes etapas:

1. **Atualização do Servidor:** Atualiza a lista de pacotes e os pacotes instalados no sistema.
2. **Instalação do Apache2:** Instala o servidor web Apache.
3. **Instalação do Unzip:** Instala a ferramenta para descompactação de arquivos.
4. **Download da Aplicação:** Baixa o código-fonte da aplicação a partir de um repositório remoto no GitHub.
5. **Implantação (Deploy):** Descompacta os arquivos e os move para o diretório padrão do Apache (`/var/www/html/`).

## Pré-requisitos

* Sistema Operacional Linux (distribuição baseada em Debian/Ubuntu).
* Permissões de superusuário (root ou via sudo).

## Como Executar

Para executar o script, siga os passos abaixo:

1. Dê permissão de execução ao arquivo:
   ```bash
   chmod +x provisionamento_servidor.sh
   ```

2. Execute o script com privilégios de administrador:
   ```bash
   sudo ./provisionamento_servidor.sh
   ```

---
Projeto desenvolvido como parte do desafio de Infraestrutura como Código da DIO.
