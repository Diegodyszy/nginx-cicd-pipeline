# Nginx CI/CD Pipeline

Pipeline automatizada de Integracao e Entrega Continua (CI/CD) utilizando GitHub Actions com um Self-Hosted Runner configurado como servico systemd em uma VM Ubuntu Server. A cada push na branch main, a esteira valida scripts Bash com ShellCheck, verifica a sintaxe do Docker Compose, atualiza os containers da aplicacao e executa um Smoke Test automatizado.

## Fluxo da Pipeline

1. Trigger: O desenvolvedor envia um commit para a branch main (git push origin main).
2. Runner Local: O GitHub Actions aciona o agente actions-runner em execucao na VM Ubuntu Server via systemd.
3. Analise Estatica (Lint): O shellcheck verifica os scripts em scripts/*.sh para bloquear erros de sintaxe ou mas praticas antes do deploy.
4. Validacao de Infraestrutura: O docker compose config -q valida o arquivo docker-compose.yml e as variaveis de ambiente.
5. Deploy: O docker compose up -d --remove-orphans recria os servicos atualizados e remove containers orfaos.
6. Smoke Test: O script ./scripts/smoke_test.sh testa o endpoint HTTP na porta 8080 para confirmar que o reverse proxy e a aplicacao responderam com sucesso.

## Arquitetura e Decisoes Tecnicas

- Orquestracao e Isolamento de Rede: Docker Compose v2 com duas redes bridge isoladas (frontend_net e backend_net). O banco de dados MySQL 8.0 fica restrito a backend_net com volume persistente (db_data), sem exposicao direta para a rede externa.
- Reverse Proxy: Container nginx:alpine atuando como porta de entrada unica na porta 8080 do host e encaminhando requisicoes internas para a API (http-echo).
- Self-Hosted Runner via systemd: O agente do GitHub Actions roda como servico do sistema operacional (svc.sh), eliminando a necessidade de abrir portas SSH para a internet para realizar deploys automatizados.
- Gestao de Segredos: Credenciais sensiveis (MYSQL_ROOT_PASSWORD, MYSQL_DATABASE) ficam isoladas em um arquivo .env local (ignorado pelo .gitignore), enquanto o contrato de variaveis fica versionado em .env.example.

## Estrutura do Repositorio

- .github/workflows/ci-cd.yml - Definicao do workflow de CI, deploy e smoke test.
- nginx/default.conf - Configuracao de proxy reverso e roteamento do Nginx.
- scripts/smoke_test.sh - Script Bash de validacao pos-deploy.
- docker-compose.yml - Definicao dos servicos, redes isoladas e volumes.
- .env.example - Template das variaveis de ambiente necessarias.
- .gitignore - Exclusao do .env e do diretorio actions-runner/.

## Como Reproduzir o Ambiente

1. Pre-requisitos na VM Ubuntu Server:
Instale o Docker Engine, o plugin Docker Compose v2 e o shellcheck, e adicione o usuario do runner ao grupo docker (sudo usermod -aG docker $USER).

2. Configurar variaveis de ambiente:
No diretorio de trabalho do runner (_work/nginx-cicd-pipeline/nginx-cicd-pipeline), crie o .env a partir do exemplo:
cp .env.example .env

3. Registrar e iniciar o Self-Hosted Runner:
Apos baixar e configurar o runner pelo menu Settings > Actions > Runners do repositorio, instale e inicie o servico:
sudo ./svc.sh install && sudo ./svc.sh start

4. Testar a esteira:
Realize qualquer alteracao na branch main e envie com git push origin main para acompanhar a execucao na aba Actions do GitHub.

## Licoes Aprendidas e Troubleshooting

- Conflito de Porta (0.0.0.0:8080): Em VMs compartilhadas com outros laboratorios Docker, a porta 8080 pode estar alocada por containers antigos. Validar portas ativas com ss -tulpn | grep 8080 e encerrar stacks anteriores com docker compose down evita falhas de bind no deploy.
- Permissao de Token (workflow scope): Commits que criam ou alteram arquivos em .github/workflows/ exigem um Personal Access Token (PAT) classico com o escopo workflow habilitado alem de repo.
- Contexto de Variaveis no Runner: Como o runner executa dentro de _work/<repo>/<repo>, o arquivo .env pSrecisa estar presente nesse diretorio de workspace para que o Docker Compose carregue as variaveis do MySQL sem alertas de valores vazios.
