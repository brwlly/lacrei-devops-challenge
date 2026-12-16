# Lacrei Saúde — Desafio DevOps

## 1. Sobre o projeto

Este projeto implementa uma API simples utilizando Django 5 e Python 3.13, com foco na construção de um fluxo de integração contínua (CI) e na aplicação de boas práticas de segurança e containerização.

O objetivo é demonstrar como automatizar verificações de qualidade, testes e construção de uma imagem Docker, criando uma base que possa evoluir para um ambiente de produção.

## 2. Tecnologias utilizadas

- Python 3.13
- Django 5
- Gunicorn
- Docker
- GitHub Actions
- Ruff
- Pytest
- Trivy (análise de vulnerabilidades da imagem Docker)

## 3. Estrutura do projeto

```text
lacrei-devops-challenge/
├── .github/
│   └── workflows/
│       └── ci.yml
├── app/
│   ├── config/
│   ├── health/
│   └── manage.py
├── tests/
│   └── test_health.py
├── .dockerignore
├── .env.example
├── .gitignore
├── Dockerfile
├── pytest.ini
├── pyproject.toml
├── requirements-dev.txt
└── requirements-prod.txt
```

## 4. Endpoint de saúde

A aplicação disponibiliza o endpoint:

`GET /health/`

Resposta esperada:

```json
{
  "status": "healthy",
  "service": "lacrei-api"
}
```

Esse endpoint permite verificar se a aplicação está respondendo às requisições HTTP.

## 5. Executando localmente

### 5.1. Clonar o repositório

```bash
git clone https://github.com/brwlly/lacrei-devops-challenge.git
cd lacrei-devops-challenge
```

### 5.2. Criar e ativar o ambiente virtual

```bash
python3.13 -m venv .venv
source .venv/bin/activate
```

### 5.3. Instalar as dependências

```bash
pip install -r requirements-dev.txt
```

### 5.4. Configurar as variáveis de ambiente

O arquivo `.env.example` apresenta as variáveis utilizadas pela aplicação. O Django utiliza variáveis de ambiente do sistema, portanto elas devem ser exportadas antes de iniciar o servidor.

```bash
export DJANGO_SECRET_KEY="uma-chave-local-de-desenvolvimento"
export DJANGO_DEBUG=True
export DJANGO_ALLOWED_HOSTS="localhost,127.0.0.1"
```

Em produção, utilize uma chave secreta forte e mantenha `DEBUG=False`.

### 5.5. Iniciar a aplicação

```bash
python app/manage.py runserver
```

A aplicação estará disponível em:

`http://127.0.0.1:8000/health/`

## 6. Executando com Docker

### 6.1. Construir a imagem

Na raiz do projeto:

```bash
docker build -t lacrei-api .
```

### 6.2. Executar o container

```bash
docker run --rm -p 8000:8000 \
  -e DJANGO_SECRET_KEY="uma-chave-segura" \
  -e DJANGO_DEBUG=False \
  -e DJANGO_ALLOWED_HOSTS="localhost,127.0.0.1" \
  lacrei-api
```

### 6.3. Testar o endpoint

```bash
curl http://localhost:8000/health/
```

Para consultar as mensagens de erro do container:

```bash
docker logs <container_id>
```

## 7. Pipeline de CI — GitHub Actions

O pipeline é executado automaticamente em eventos de `push` e `pull_request` direcionados à branch `main`.

O fluxo contém as seguintes etapas:

1. Checkout do repositório.
2. Configuração do Python 3.13.
3. Instalação das dependências de desenvolvimento.
4. Análise estática do código com Ruff.
5. Execução dos testes automatizados com Pytest.
6. Construção da imagem Docker.

### Fluxo da pipeline

```mermaid
flowchart TD
    A[Push ou Pull Request na main] --> B[GitHub Actions]
    B --> C[Checkout do código]
    C --> D[Configuração do Python 3.13]
    D --> E[Instalação das dependências]
    E --> F[Ruff - qualidade do código]
    F --> G[Pytest - testes automatizados]
    G --> H[Build da imagem Docker]
    H --> I[Pipeline concluída]
```

A pipeline utiliza `permissions: contents: read`, limitando as permissões do workflow à leitura do conteúdo do repositório.

**Resultado da validação:** Ruff, Pytest e a verificação do Django foram executados localmente com sucesso. O workflow também foi executado com sucesso no GitHub Actions.

## 8. Segurança

Foram adotadas medidas para reduzir riscos na execução e manutenção da aplicação:

- **Variáveis de ambiente:** configurações sensíveis, como a `SECRET_KEY`, são fornecidas por variáveis de ambiente.
- **Arquivo de exemplo:** `.env.example` documenta as variáveis necessárias sem conter credenciais reais.
- **Gitignore:** arquivos de ambiente e outros arquivos locais são excluídos do controle de versão.
- **Dockerignore:** evita copiar arquivos desnecessários, como o ambiente virtual e arquivos do Git, para a imagem.
- **Usuário sem privilégios:** o container executa a aplicação com um usuário não root.
- **Dependências separadas:** dependências de desenvolvimento e de execução são mantidas em arquivos distintos.
- **Permissões do CI:** o workflow utiliza permissões mínimas de leitura.

### 8.1. CORS e HTTPS

A aplicação não possui uma configuração permissiva de CORS. Como o desafio não define uma origem de frontend, a estratégia é manter o acesso cross-origin restrito e configurar uma lista de origens confiáveis caso a integração com um frontend seja necessária.

Em uma implantação de produção, o tráfego HTTPS deverá ser terminado em um Application Load Balancer (ALB), com certificado TLS gerenciado pelo AWS Certificate Manager.

### 8.2. Checklist de segurança

**Medidas implementadas:**

- [x] Segredos configurados por variáveis de ambiente.
- [x] Arquivo `.env.example` sem credenciais reais.
- [x] Arquivos de ambiente excluídos do Git.
- [x] `.dockerignore` configurado.
- [x] Container executado com usuário não root.
- [x] Dependências de desenvolvimento separadas das dependências de produção.
- [x] Permissões mínimas configuradas no GitHub Actions (`contents: read`).

**Medidas previstas para produção:**

- [ ] HTTPS/TLS configurado por meio de um Application Load Balancer.
- [ ] Segredos gerenciados por serviço apropriado, como AWS Secrets Manager.
- [ ] Políticas IAM específicas para cada serviço.
- [ ] Centralização de logs e configuração de alertas.
- [ ] Revisão e atualização contínua das vulnerabilidades identificadas na imagem Docker.

## 9. Observabilidade

A aplicação utiliza Gunicorn como servidor WSGI dentro do container.

As mensagens de erro do servidor são encaminhadas para a saída de erro do container, podendo ser consultadas por meio de `docker logs`.

O endpoint `/health/` oferece uma verificação básica da disponibilidade da aplicação.

Como evolução, é possível integrar a aplicação ao Amazon CloudWatch para centralização de logs, criação de métricas e configuração de alarmes.

## 10. Estratégia de implantação proposta

Embora o desafio não inclua uma implantação real em nuvem, uma possibilidade de evolução seria utilizar os seguintes serviços AWS:

- **Amazon ECR:** armazenamento das imagens Docker.
- **Amazon ECS com Fargate:** execução dos containers sem gerenciamento direto de servidores.
- **Application Load Balancer:** distribuição de tráfego e terminação HTTPS.
- **AWS Certificate Manager:** gerenciamento de certificados TLS.
- **Amazon CloudWatch:** centralização de logs e monitoramento.
- **AWS IAM:** controle de permissões dos serviços.

### Fluxo proposto

```mermaid
flowchart TD
    A[GitHub] --> B[GitHub Actions]
    B --> C[Verificações e testes]
    C --> D[Build da imagem Docker]
    D --> E[Amazon ECR]
    E --> F[Amazon ECS Fargate]
    F --> G[Application Load Balancer]
    G --> H[Usuários via HTTPS]
    F --> I[Amazon CloudWatch]
```

Esse fluxo representa uma arquitetura sugerida para uma próxima etapa. O deploy na AWS não faz parte da implementação atual.

### IAM

Na arquitetura proposta, as permissões devem seguir o princípio do menor privilégio. Cada serviço deve receber somente as permissões necessárias para executar suas funções, evitando credenciais administrativas ou permissões excessivas.

## 11. Estratégia de rollback

Em uma implantação futura utilizando ECS, cada versão da aplicação poderá ser identificada por uma tag específica da imagem Docker.

Caso uma nova versão apresente problemas, o rollback poderá ser realizado da seguinte forma:

1. Identificar a última imagem considerada estável no Amazon ECR.
2. Atualizar a definição da tarefa do ECS para utilizar a imagem anterior.
3. Atualizar o serviço ECS para utilizar a nova revisão da definição da tarefa.
4. Verificar se a aplicação voltou a responder corretamente pelo endpoint `/health/`.
5. Acompanhar os logs para confirmar a estabilidade da aplicação.

Essa abordagem permite retornar a uma versão conhecida sem depender da reconstrução da imagem anterior.

## 12. Erros encontrados e decisões técnicas

Durante o desenvolvimento, alguns pontos exigiram ajustes:

- **Organização das dependências:** inicialmente, as dependências estavam concentradas em um único arquivo. A separação entre `requirements-dev.txt` e `requirements-prod.txt` permitiu manter ferramentas de teste e qualidade fora da imagem de produção.
- **Análise de vulnerabilidades:** a análise da imagem Docker com Trivy identificou vulnerabilidades em pacotes do sistema operacional. Foram realizados ajustes na construção da imagem, mas ainda existem vulnerabilidades que exigem acompanhamento e atualização contínua.
- **Configuração do CI:** após a separação das dependências, o workflow foi atualizado para utilizar o arquivo correto como referência do cache e da instalação.

As decisões técnicas priorizaram simplicidade, segurança e facilidade de manutenção, evitando adicionar ferramentas que não fossem necessárias ao escopo atual.

## 13. Melhorias futuras

- Publicação automática das imagens no Amazon ECR.
- Implantação contínua no ECS Fargate.
- Monitoramento centralizado com CloudWatch.
- Análise automatizada de vulnerabilidades das imagens Docker.
- Ampliação da cobertura de testes.
- Configuração de CORS e políticas de segurança conforme as necessidades do ambiente de produção.
- Implementação de alertas utilizando Amazon SNS ou integração com Slack.

## 14. Uso de IA e Refatoração

O ChatGPT foi utilizado como ferramenta de apoio durante o desenvolvimento, principalmente para esclarecer conceitos, revisar configurações e auxiliar na construção do Dockerfile e do workflow de CI.

As sugestões da IA foram analisadas e testadas antes de serem incorporadas ao projeto.

Durante o processo, a análise de vulnerabilidades com Trivy identificou problemas em pacotes do sistema operacional da imagem Docker. A partir disso, foram realizados ajustes na construção da imagem e na instalação das dependências. Mesmo após os ajustes, algumas vulnerabilidades permaneceram, sendo registradas como pontos de atenção para futuras atualizações.

Também foram revisadas a separação entre dependências de desenvolvimento e produção e as permissões do workflow.

A IA foi utilizada como apoio, não como substituta da validação técnica. Os comandos, testes e configurações foram executados e verificados no ambiente do projeto.

Nenhum segredo, token ou dado pessoal real foi compartilhado nos prompts.

---

**Projeto desenvolvido como parte do desafio técnico para voluntariado DevOps da Lacrei Saúde.**