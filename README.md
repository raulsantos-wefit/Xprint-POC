# Rancher Pods POC

POC para validar a criação, listagem, leitura e remoção de Pods em um cluster Kubernetes gerenciado pelo Rancher, utilizando chamadas HTTP via Postman.

Neste primeiro momento, a POC não possui backend, frontend ou banco de dados.
O objetivo é validar se conseguimos interagir diretamente com a API do Rancher/Kubernetes para manipular recursos Kubernetes.

---

## Objetivo da POC

Validar o seguinte fluxo:

```text
Postman
   ↓
Rancher API / Kubernetes API via Rancher
   ↓
Cluster Kubernetes local
   ↓
Namespace
   ↓
Pod
```

A POC cobre:

* Subir o Rancher localmente em container Docker
* Acessar a interface web do Rancher
* Criar uma API Key no Rancher
* Configurar variáveis no Postman
* Listar clusters via API
* Criar um namespace via API
* Criar um Pod via API
* Listar Pods via API
* Ler um Pod específico via API
* Deletar um Pod via API

---

## Tecnologias utilizadas

* Windows 11
* WSL2 com Ubuntu
* Docker Desktop integrado ao WSL
* Rancher rodando em container
* Kubernetes local gerenciado pelo Rancher
* Postman
* API do Rancher
* Kubernetes API via Rancher Proxy

---

## Pré-requisitos

Antes de iniciar, é necessário ter:

* WSL2 instalado e funcionando
* Ubuntu configurado no WSL
* Docker Desktop instalado no Windows
* Integração do Docker Desktop com Ubuntu/WSL ativada
* Docker funcionando dentro do Ubuntu
* Postman instalado no Windows

Validar Docker dentro do Ubuntu:

```bash
docker --version
docker compose version
docker ps
```

Caso o comando `docker ps` retorne erro de permissão, adicionar o usuário atual ao grupo `docker`:

```bash
sudo usermod -aG docker $USER
```

Depois, no PowerShell do Windows:

```powershell
wsl --shutdown
```

Abrir novamente o Ubuntu e testar:

```bash
docker ps
```

---

## 1. Subindo o Rancher em container

Dentro do Ubuntu/WSL, execute:

```bash
docker run -d \
  --restart=unless-stopped \
  --privileged \
  --name rancher \
  -p 8080:80 \
  -p 8443:443 \
  rancher/rancher:latest
```

Verificar se o container está rodando:

```bash
docker ps
```

Acompanhar os logs:

```bash
docker logs -f rancher
```

O Rancher pode levar alguns minutos para iniciar completamente.

---

## 2. Acessando o Rancher

No navegador do Windows, acessar:

```text
https://localhost:8443
```

Como o ambiente é local, o navegador pode exibir um alerta de certificado não confiável.
Para esta POC, é possível avançar mesmo com o aviso.

---

## 3. Obtendo a senha inicial do Rancher

No Ubuntu/WSL, executar:

```bash
docker logs rancher 2>&1 | grep "Bootstrap Password:"
```

O retorno será parecido com:

```text
Bootstrap Password: xxxxxxxx
```

Utilizar essa senha para o primeiro login no Rancher.

Depois do login, o Rancher solicitará:

* Definição de uma nova senha
* Confirmação da URL do servidor

Para ambiente local, utilizar:

```text
https://localhost:8443
```

---

## 4. Criando API Key no Rancher

Na interface do Rancher:

```text
Avatar do usuário
↓
Account & API Keys
↓
API Keys
↓
Create API Key
```

Criar uma nova chave e copiar os valores:

```text
Access Key
Secret Key
```

Importante: o Secret Key normalmente é exibido apenas uma vez.
Guardar esse valor temporariamente apenas para a POC.

Não versionar Access Key ou Secret Key no Git.

---

## 5. Configurando o ambiente no Postman

Criar um environment chamado:

```text
Local
```

Adicionar as seguintes variáveis:

```text
BaseURL    = https://localhost:8443
access-key = <sua-access-key>
secret-key = <sua-secret-key>
clusterId  = local
namespace  = wkps-poc
podName    = wkps-pod-001
```

Observação:

O `BaseURL` precisa usar HTTPS:

```text
https://localhost:8443
```

Não usar:

```text
http://localhost:8443
```

Caso contrário, o Postman pode retornar:

```text
Client sent an HTTP request to an HTTPS server.
```

---

## 6. Desabilitando verificação SSL no Postman

Como o Rancher local utiliza certificado autoassinado, pode ser necessário desabilitar a validação SSL no Postman.

No Postman:

```text
Settings
↓
General
↓
SSL certificate verification
↓
OFF
```

---

## 7. Autenticação no Postman

Em todas as requisições, usar:

```text
Authorization
Type: Basic Auth
```

Configurar:

```text
Username: {{access-key}}
Password: {{secret-key}}
```

O Postman vai gerar automaticamente o header `Authorization`.

---

## 8. Listar clusters

### Request

```http
GET {{BaseURL}}/v3/clusters
```

### Auth

```text
Basic Auth
Username: {{access-key}}
Password: {{secret-key}}
```

### Resultado esperado

Status:

```text
200 OK
```

No body, procurar pelo cluster local:

```json
{
  "id": "local",
  "name": "local",
  "state": "active"
}
```

Para esta POC, o `clusterId` utilizado será:

```text
local
```

---

## 9. Criar namespace

### Request

```http
POST {{BaseURL}}/k8s/clusters/{{clusterId}}/api/v1/namespaces
```

### Headers

```http
Content-Type: application/json
Accept: application/json
```

### Body

```json
{
  "apiVersion": "v1",
  "kind": "Namespace",
  "metadata": {
    "name": "wkps-poc"
  }
}
```

### Resultado esperado

Status esperado:

```text
201 Created
```

ou:

```text
200 OK
```

O retorno deve conter:

```json
{
  "kind": "Namespace",
  "metadata": {
    "name": "wkps-poc"
  }
}
```

---

## 10. Ler namespace específico

### Request

```http
GET {{BaseURL}}/k8s/clusters/{{clusterId}}/api/v1/namespaces/{{namespace}}
```

### Resultado esperado

Status:

```text
200 OK
```

O retorno deve conter:

```json
{
  "kind": "Namespace",
  "metadata": {
    "name": "wkps-poc"
  }
}
```

---

## 11. Criar Pod

### Request

```http
POST {{BaseURL}}/k8s/clusters/{{clusterId}}/api/v1/namespaces/{{namespace}}/pods
```

### Headers

```http
Content-Type: application/json
Accept: application/json
```

### Body

```json
{
  "apiVersion": "v1",
  "kind": "Pod",
  "metadata": {
    "name": "wkps-pod-001",
    "labels": {
      "app": "wkps",
      "wkps.wefit.io/id": "wkps-pod-001",
      "wkps.wefit.io/requested-by": "postman"
    }
  },
  "spec": {
    "containers": [
      {
        "name": "wkps-container",
        "image": "nginx:alpine",
        "ports": [
          {
            "containerPort": 80
          }
        ],
        "resources": {
          "requests": {
            "cpu": "100m",
            "memory": "128Mi"
          },
          "limits": {
            "cpu": "250m",
            "memory": "256Mi"
          }
        }
      }
    ]
  }
}
```

### Resultado esperado

Status:

```text
201 Created
```

O retorno deve conter:

```json
{
  "kind": "Pod",
  "metadata": {
    "name": "wkps-pod-001",
    "namespace": "wkps-poc"
  }
}
```

---

## 12. Listar Pods do namespace

### Request

```http
GET {{BaseURL}}/k8s/clusters/{{clusterId}}/api/v1/namespaces/{{namespace}}/pods
```

### Resultado esperado

Status:

```text
200 OK
```

O retorno deve ser uma lista de Pods:

```json
{
  "kind": "PodList",
  "items": []
}
```

Se o Pod tiver sido criado corretamente, ele aparecerá dentro de `items`.

---

## 13. Listar Pods filtrando por label

### Request

```http
GET {{BaseURL}}/k8s/clusters/{{clusterId}}/api/v1/namespaces/{{namespace}}/pods?labelSelector=app%3Dwkps
```

O valor `%3D` representa o caractere `=` codificado na URL.

Equivale a:

```text
labelSelector=app=wkps
```

### Resultado esperado

Retornar apenas Pods com a label:

```json
{
  "app": "wkps"
}
```

---

## 14. Ler um Pod específico

### Request

```http
GET {{BaseURL}}/k8s/clusters/{{clusterId}}/api/v1/namespaces/{{namespace}}/pods/{{podName}}
```

Exemplo resolvido:

```http
GET https://localhost:8443/k8s/clusters/local/api/v1/namespaces/wkps-poc/pods/wkps-pod-001
```

### Resultado esperado

Status:

```text
200 OK
```

O retorno deve conter:

```json
{
  "kind": "Pod",
  "metadata": {
    "name": "wkps-pod-001",
    "namespace": "wkps-poc"
  },
  "status": {
    "phase": "Running"
  }
}
```

Possíveis valores para `status.phase`:

```text
Pending
Running
Succeeded
Failed
Unknown
```

---

## 15. Deletar um Pod

### Request

```http
DELETE {{BaseURL}}/k8s/clusters/{{clusterId}}/api/v1/namespaces/{{namespace}}/pods/{{podName}}
```

### Body opcional

```json
{
  "apiVersion": "v1",
  "kind": "DeleteOptions",
  "gracePeriodSeconds": 0
}
```

### Resultado esperado

Status:

```text
200 OK
```

ou:

```text
202 Accepted
```

Depois, validar listando novamente:

```http
GET {{BaseURL}}/k8s/clusters/{{clusterId}}/api/v1/namespaces/{{namespace}}/pods
```

O Pod `wkps-pod-001` não deve mais aparecer ou deve aparecer temporariamente com estado de término.

---

## 16. Deletar namespace da POC

Ao finalizar os testes, é possível remover o namespace inteiro:

```http
DELETE {{BaseURL}}/k8s/clusters/{{clusterId}}/api/v1/namespaces/{{namespace}}
```

Isso remove os recursos dentro do namespace.

Usar com cuidado.

---

## 17. Validando pela interface do Rancher

Após criar o Pod pelo Postman, também é possível validar pela interface do Rancher.

Acessar:

```text
https://localhost:8443
```

Depois navegar para:

```text
Cluster local
↓
Workloads
↓
Pods
```

ou:

```text
Cluster local
↓
More Resources
↓
Core
↓
Pods
```

O Pod esperado é:

```text
wkps-pod-001
```

---

## 18. Problemas comuns

### Erro: Client sent an HTTP request to an HTTPS server

Causa provável:

O `BaseURL` está usando `http` em vez de `https`.

Errado:

```text
http://localhost:8443
```

Correto:

```text
https://localhost:8443
```

---

### Erro: SSL certificate problem

Causa provável:

Certificado autoassinado do Rancher local.

Solução no Postman:

```text
Settings
↓
General
↓
SSL certificate verification
↓
OFF
```

---

### Erro: Invalid protocol: get https:

Causa provável:

Foi digitado `GET` dentro do campo da URL.

Errado:

```text
GET {{BaseURL}}/k8s/clusters/local/api/v1/namespaces/wkps-poc/pods
```

Correto:

```text
{{BaseURL}}/k8s/clusters/local/api/v1/namespaces/wkps-poc/pods
```

O método `GET` deve ser selecionado no dropdown do Postman, não escrito na URL.

---

### Erro: 401 Unauthorized

Causas prováveis:

* API Key inválida
* Secret Key incorreta
* Variáveis do Postman não preenchidas
* Ambiente errado selecionado no Postman

Validar:

```text
Authorization
Type: Basic Auth
Username: {{access-key}}
Password: {{secret-key}}
```

---

### Erro: 404 Not Found ao buscar Pod

Causas prováveis:

* Namespace incorreto
* Nome do Pod incorreto
* Pod já foi deletado
* `clusterId` incorreto

Validar:

```http
GET {{BaseURL}}/k8s/clusters/{{clusterId}}/api/v1/namespaces/{{namespace}}/pods
```

---

### Erro: Namespace já existe

Se tentar criar o namespace novamente, o Kubernetes pode retornar erro de conflito.

Soluções:

* Usar o namespace existente
* Deletar o namespace e recriar
* Criar outro namespace para teste

---

## 19. Checklist da POC

* [ ] Docker funcionando no WSL
* [ ] Rancher rodando em container
* [ ] Rancher acessível em `https://localhost:8443`
* [ ] Senha inicial obtida pelos logs
* [ ] Login realizado no Rancher
* [ ] API Key criada
* [ ] Environment configurado no Postman
* [ ] SSL verification desabilitado no Postman
* [ ] `GET /v3/clusters` funcionando
* [ ] Namespace `wkps-poc` criado via API
* [ ] Namespace `wkps-poc` lido via API
* [ ] Pod `wkps-pod-001` criado via API
* [ ] Pods listados via API
* [ ] Pod específico lido via API
* [ ] Pod deletado via API
* [ ] Validação visual feita no Rancher UI

---

## 20. Próximos passos

Depois desta POC, os próximos passos naturais são:

1. Criar uma collection do Postman versionada no repositório
2. Criar exemplos para `Deployment` além de `Pod`
3. Criar exemplos para `Job`
4. Criar endpoints em um backend Node.js/NestJS
5. Fazer o backend chamar a API do Rancher/Kubernetes
6. Adicionar regras de negócio para criação, listagem e finalização de WKPS
7. Adicionar controle de expiração automática
8. Avaliar persistência em banco de dados
9. Criar auditoria de criação/finalização
10. Definir limites de CPU/memória permitidos por workspace

---

## Observação importante

Nesta POC, estamos criando Pods diretamente.

Isso é suficiente para validar a comunicação com a API do Rancher/Kubernetes, mas em uma solução mais robusta provavelmente será melhor criar recursos como:

* `Deployment`, para workloads que precisam permanecer rodando
* `Job`, para execuções pontuais que terminam após o processamento

Pods criados diretamente não possuem controlador responsável por recriá-los caso sejam removidos ou falhem.
