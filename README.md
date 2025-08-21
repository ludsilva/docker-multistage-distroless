# Python Docker Image com Multi-Stage Build

## 📝 Descrição
Este repositório contém um exemplo de como criar uma imagem Docker distroless para uma aplicação Flask Python utilizando o conceito de Multi-Stage Build. O objetivo principal foi otimizar a imagem final, reduzindo seu tamanho e melhorando a segurança ao incluir apenas o essencial para executar a aplicação.

Trata-se de uma API simples que retorna status HTTP 200 (OK) e 404 (Not found).

## 🛠️ Tecnologias Utilizadas

- **Python**: Linguagem de programação.
- **Flask**: Framework para a API web.
- **Docker**: Containerização da aplicação.
- **Cosign**: Para assinar a imagem do Docker.
- **Trivy**: Ferramenta de escaneamento de vulnerabilidades.

## Como Rodar a Aplicação
Como a imagem já está construída, assinada e disponível no Docker Hub, não é necessário fazer o build localmente. Basta seguir os passos abaixo para fazer o pull e rodar o container.

**1. Pré-requisitos**

Certifique-se de que você tem o [Docker](https://docs.docker.com/engine/install/) instalado.

**2. Pull da Imagem do Docker Hub**
Execute o seguinte comando para baixar a imagem.

```bash
docker pull ludsilva/api-python-distroless:1.0
```

**3. Rodar o container**

```bash
docker run -d --name api-python-distroless -p 3000:3000 ludsilva/api-python-distroless:1.0
```
A API estará acessível em http://localhost:3000.

#### Teste com Restfox
![restfox](./img/api-test.png)

## 🔒 Segurança e Autenticidade

### Trivy Report
A imagem foi escaneada com o Trivy antes de ser publicada, e não foram detectadas vulnerabilidades na imagem wolfi e nas libs Python.

![trivy report](./img/Trivy%20report.png)

### Assinatura da Imagem com Cosign
Para garantir que a imagem não foi alterada e é autêntica, você pode verificar sua assinatura. A chave pública utilizada para a assinatura está disponível neste repositório como ``cosign.pub``.

Baixe a chave pública (cosign.pub) do repositório.

Execute o comando a seguir para verificar a imagem:
```bash
cosign verify --key cosign.pub docker.io/ludsilva/api-python-distroless:1.0
```

## 📂 Estrutura do Projeto

- ``app.py``: código da simple API em Flask;
- ``requirements.txt``: dependências do Python;
- ``Dockerfile``: imagem docker;
- ``.gitignore``: Lista os arquivos e diretórios que o Git deve ignorar (como o ambiente virtual .venv);
- ``cosign.pub``: chave pública para verificação da assinatura da imagem.

## Licença
Este projeto é distribuído sob a licença GNU General Public License v3.0. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.