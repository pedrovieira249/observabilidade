# Projeto de Observabilidade com Elastic Stack

Um projeto educacional para aprender e testar as ferramentas da Elastic Stack, focando em observabilidade e monitoramento de aplicações e infraestrutura.

## 📋 Índice

- [Sobre o Projeto](#sobre-o-projeto)
- [Ferramentas Utilizadas](#ferramentas-utilizadas)
- [Pré-requisitos](#pré-requisitos)
- [Instalação e Configuração](#instalação-e-configuração)
- [Como Executar](#como-executar)
- [Solucionando Problemas](#solucionando-problemas)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Próximos Passos](#próximos-passos)

---

## Sobre o Projeto

Este projeto demonstra como configurar e utilizar a **Elastic Stack** para observabilidade e monitoramento. É um ambiente de teste perfeito para aprender sobre:

- **Coleta de métricas** de infraestrutura e aplicações
- **Monitoramento de disponibilidade** de serviços
- **Rastreamento de performance** de aplicações (APM)
- **Visualização de dados** em tempo real
- **Análise e correlação** de dados de observabilidade

---

## Ferramentas Utilizadas

### 🔍 **Elasticsearch**

#### O que é?
Elasticsearch é um mecanismo de busca e análise distribuído, baseado em JSON, construído sobre Apache Lucene. É a base de toda a Elastic Stack, armazenando todos os dados de observabilidade.

#### Como funciona?
- **Armazenamento**: Recebe e indexa dados estruturados (métricas, logs, eventos)
- **Busca**: Oferece buscas de texto completo extremamente rápidas
- **Análise**: Realiza agregações e análises em tempo real sobre grandes volumes de dados
- **Distribuição**: Pode ser escalado horizontalmente para lidar com crescimento de dados

#### Aplicabilidades
- Armazenamento centralizado de métricas e logs
- Análise de séries temporais
- Busca full-text em logs estruturados
- Base para visualizações em tempo real

#### Características principais
- **Versão**: 7.13.0
- **Porta**: 9200 (API REST)
- **Armazenamento**: Volume Docker persistente (`elasticsearch_data`)
- **Memória**: Configurada com 512MB (-Xms512m -Xmx512m)

---

### 📊 **Kibana**

#### O que é?
Kibana é a plataforma de visualização e exploração de dados da Elastic Stack. Fornece uma interface web intuitiva para consultar, visualizar e entender dados armazenados no Elasticsearch.

#### Como funciona?
- **Interface gráfica**: Dashboard web para interagir com dados
- **Consultas dinâmicas**: Cria consultas sem necessidade de código
- **Dashboards**: Agrupa múltiplas visualizações em um único lugar
- **Alertas**: Configura notificações baseadas em condições de dados
- **Dev Tools**: Ferramentas para executar queries e explorar dados

#### Aplicabilidades
- Visualização de métricas e logs em tempo real
- Criação de dashboards customizados
- Diagnóstico de problemas operacionais
- Exploração ad-hoc de dados
- Monitoramento de alertas

#### Características principais
- **Versão**: 7.13.0
- **Porta**: 5601
- **Conexão**: Se conecta ao Elasticsearch automaticamente

---

### 📈 **Metricbeat**

#### O que é?
Metricbeat é um agente lightweight que coleta métricas de sistemas operacionais e serviços (como Docker, Kubernetes, MySQL, etc.) e as envia para o Elasticsearch.

#### Como funciona?
- **Coleta periódica**: Recolhe métricas em intervalos configurados
- **Múltiplos módulos**: Suporta centenas de integrações pré-configuradas
- **Lightweight**: Consome poucos recursos
- **Enriquecimento**: Adiciona contexto aos dados coletados
- **Shipper**: Envia dados diretamente ao Elasticsearch

#### Aplicabilidades
- Monitoramento de CPU, memória, disco e rede
- Coleta de métricas de containers Docker
- Monitoramento de serviços específicos (banco de dados, web servers, etc.)
- Criação de alertas baseados em limiares de métricas
- Análise de tendências históricas

#### Características principais
- **Versão**: 7.13.0
- **Modo de execução**: Container Docker como serviço
- **Configuração**: Via arquivo `beats/metric/metricbeat.yml`
- **Acesso ao Docker**: Compartilha socket do Docker (`/var/run/docker.sock`)

---

### ❤️ **Heartbeat**

#### O que é?
Heartbeat é um agente que monitora a disponibilidade e latência de serviços através de verificações periódicas (pings ICMP, HTTP requests, DNS queries, etc.).

#### Como funciona?
- **Verificações ativas**: Testa regularmente a disponibilidade de endpoints
- **Múltiplos protocolos**: Suporta HTTP, TCP, ICMP, DNS
- **Medição de latência**: Registra tempo de resposta
- **Status de saúde**: Rastreia mudanças de disponibilidade
- **Alertas automáticos**: Detecta outages e degradações

#### Aplicabilidades
- Monitoramento de uptime de serviços web
- Detecção de outages
- Verificação de latência de endpoints
- Monitoramento de saúde de APIs
- SLA (Service Level Agreement) compliance
- Alertas de indisponibilidade

#### Características principais
- **Versão**: 7.13.0
- **Tipo**: Verificações sintéticas (simula comportamento do usuário)
- **Configuração**: Via arquivo `beats/heartbeat/heartbeat.yml`
- **Integração Kibana**: Envia dados para visualização em tempo real

---

### 🎯 **APM (Application Performance Monitoring)**

#### O que é?
APM Server é uma componente da Elastic Stack que recebe, processa e armazena dados de performance de aplicações enviados pelos agentes APM. Permite rastreamento de transações, erros e performance de código em tempo real.

#### Como funciona?
- **Agentes em aplicações**: Instrumentam o código para coletar dados
- **Coleta de transações**: Registra cada requisição processada
- **Rastreamento distribuído**: Segue requisições através de múltiplos serviços
- **Captura de erros**: Registra exceções e stack traces
- **Métricas de JVM**: Coleta dados de heap, garbage collection, etc.
- **Correlação**: Conecta transações, spans e errors

#### Aplicabilidades
- Diagnóstico de gargalos de performance
- Detecção de transações lentas
- Rastreamento de erros em produção
- Análise de causas raiz de problemas
- Monitoramento de dependências (banco de dados, APIs externas)
- Debugging remoto sem logs

#### Características principais
- **Versão**: 7.13.0 (OSS - Open Source)
- **Porta**: 8200
- **Configuração**: Via arquivo `apm/apm-server.yml`
- **Integração**: Funciona com agentes APM em várias linguagens (Java, Python, Node.js, etc.)

---

## Pré-requisitos

- **Docker**: Versão 20.10 ou superior
- **Docker Compose**: Versão 1.29 ou superior
- **Sistema Operacional**: Linux, macOS ou Windows (com WSL2)
- **Memória RAM**: Mínimo 4GB disponível
- **Espaço em disco**: Mínimo 5GB para dados

### Verificar instalação

```bash
docker --version
docker-compose --version
```

---

## Instalação e Configuração

### 1. Preparar o Ambiente

#### Ajustar vm.max_map_count (Necessário para Elasticsearch)

Se você receber o erro:
```
bootstrap check failure [1] of [1]: max virtual memory areas vm.max_map_count [65530] is too low, increase to at least [262144]
```

Execute:
```bash
sudo sysctl -w vm.max_map_count=262144
```

Para fazer esta alteração permanente, edite `/etc/sysctl.conf`:
```bash
sudo bash -c 'echo "vm.max_map_count=262144" >> /etc/sysctl.conf'
sudo sysctl -p
```

### 2. Configurar Permissões de Arquivos

A pasta `elasticsearch_data` precisa de permissões corretas para que o Elasticsearch possa salvar dados:

```bash
# Alterar proprietário da pasta para o usuário correto
sudo chown -R 1000:1000 ./elasticsearch_data

# Ajustar permissões de leitura/escrita
sudo chmod -R 775 ./elasticsearch_data
```

### 3. Configurar Metricbeat

Na pasta `beats/metric`, o arquivo de configuração precisa ter permissão de root:

```bash
cd beats/metric
sudo chown root metricbeat.yml
cd ../..
```

### 4. Estrutura de Diretórios

Certifique-se que a estrutura está correta:

```
observabilidade/
├── docker-compose.yaml
├── README.md
├── apm/
│   └── apm-server.yml
├── beats/
│   ├── metric/
│   │   └── metricbeat.yml
│   └── heartbeat/
│       └── heartbeat.yml
└── elasticsearch_data/
```

---

## Como Executar

### 1. Iniciar os Containers

```bash
# No diretório raiz do projeto
docker-compose up -d
```

Este comando irá:
- Baixar as imagens Docker necessárias
- Criar e iniciar todos os containers
- Estabelecer a rede de comunicação
- Montar volumes de dados

### 2. Verificar Status

```bash
# Ver status dos containers
docker-compose ps

# Ver logs em tempo real
docker-compose logs -f

# Ver logs de um serviço específico
docker-compose logs -f elasticsearch
docker-compose logs -f kibana
```

### 3. Acessar as Interfaces

- **Kibana**: http://localhost:5601
  - Interface web para visualizar dados e criar dashboards

- **Elasticsearch**: http://localhost:9200
  - API REST para consultas diretas

- **APM Server**: http://localhost:8200
  - Endpoint para receber dados de agentes APM

### 4. Executar a Aplicação de Teste (Microserviço Django)

Após iniciar a infraestrutura de observabilidade, você pode executar uma aplicação de teste para gerar dados:

#### 4.1 Acessar a pasta app

```bash
cd app
```

#### 4.2 Iniciar a aplicação

```bash
docker-compose up -d --build
```

Este comando irá:
- Construir a imagem Docker da aplicação Django
- Iniciar a aplicação Django (porta 8000)
- Iniciar PostgreSQL para banco de dados (porta 5432)
- Iniciar PgAdmin para gerenciamento do banco (porta 9001)
- Iniciar Nginx como proxy reverso (porta 8280)
- Conectar todos à rede de observabilidade

#### 4.3 Acessar a Aplicação

- **Aplicação Django**: http://localhost:8000
- **Nginx (Proxy)**: http://localhost:8280
- **PgAdmin**: http://localhost:9001
  - Email: `admin@admin.com.br`
  - Senha: `123456`

#### 4.4 Gerar Dados e Observabilidade

Faça requisições à aplicação para gerar dados de APM, métricas e logs:

```bash
# Fazer requisições para gerar dados
curl http://localhost:8000/
curl http://localhost:8280/

# Ou acesse via navegador
# Isso enviará dados para o APM Server
```

#### 4.5 Visualizar Dados no Kibana

Agora você poderá ver:
- **Transações de APM**: Tempo de resposta da aplicação Django
- **Erros**: Se houver exceções na aplicação
- **Métricas do Container**: CPU, memória da aplicação
- **Disponibilidade**: Heartbeat monitorando os endpoints

Acesse: http://localhost:5601/app/apm

#### 4.6 Parar a Aplicação

```bash
# Dentro da pasta app
docker-compose down

# Ou parar sem remover
docker-compose stop

# Para voltar à raiz
cd ..
```

### 5. Parar Toda a Infraestrutura

```bash
# Parar a infraestrutura de observabilidade (raiz do projeto)
docker-compose stop

# Parar e remover containers
docker-compose down

# Remover também volumes (CUIDADO: deleta dados!)
docker-compose down -v
```

---

## Solucionando Problemas

### Problema 1: vm.max_map_count muito baixo

**Erro**:
```
bootstrap check failure [1] of [1]: max virtual memory areas vm.max_map_count [65530] is too low, increase to at least [262144]
```

**Solução**:
```bash
sudo sysctl -w vm.max_map_count=262144

# Para persistir a mudança
sudo bash -c 'echo "vm.max_map_count=262144" >> /etc/sysctl.conf'
sudo sysctl -p
```

---

### Problema 2: Permissões de arquivo/diretório

**Erro**: Elasticsearch não consegue escrever dados ou Metricbeat não inicia

**Solução**:
```bash
# Para elasticsearch_data
sudo chown -R 1000:1000 ./elasticsearch_data
sudo chmod -R 775 ./elasticsearch_data

# Para metricbeat.yml
cd beats/metric
sudo chown root metricbeat.yml
cd ../..
```

---

### Problema 3: Elasticsearch não conecta com Kibana

**Possíveis causas**:
- Elasticsearch ainda está iniciando (pode levar 30-60 segundos)
- Problema de rede entre containers

**Solução**:
```bash
# Aguarde alguns segundos e tente novamente
docker-compose logs elasticsearch

# Se persistir, reinicie
docker-compose restart elasticsearch
docker-compose restart kibana
```

---

### Problema 4: Sem dados aparecendo no Kibana

**Possíveis causas**:
- Metricbeat ou Heartbeat não estão conectando ao Elasticsearch
- Índices não foram criados ainda

**Solução**:
```bash
# Verificar logs do metricbeat
docker-compose logs metricbeat

# Verificar índices criados
curl http://localhost:9200/_cat/indices

# Aguardar alguns minutos para dados serem coletados
```

---

### Problema 5: Erro "Cannot connect to Docker daemon"

**Causa**: Metricbeat não tem acesso ao Docker socket

**Solução**:
```bash
# Adicionar usuário ao grupo docker (se necessário)
sudo usermod -aG docker $USER
newgrp docker

# Ou executar com permissões corretas
sudo docker-compose up -d
```

---

### Problema 6: Erro "config file can only be writable by the owner"

**Senário**: Ao iniciar o Metricbeat, você vê o seguinte erro nos logs:
```bash
docker logs metricbeat
docker logs heartbeat
docker logs apm
```

**Erro**:
```
Exiting: error loading config file: config file ("metricbeat.yml") can only be writable by the owner but the permissions are "-rw-rw-r--" (to fix the permissions use: 'chmod go-w /usr/share/metricbeat/metricbeat.yml')

Exiting: error loading config file: config file ("heartbeat.yml") can only be writable by the owner but the permissions are "-rw-rw-r--" (to fix the permissions use: 'chmod go-w /usr/share/heartbeat/heartbeat.yml')

Exiting: error loading config file: config file ("apm-server.yml") can only be writable by the owner but the permissions are "-rw-rw-r--" (to fix the permissions use: 'chmod go-w /usr/share/apm-server/apm-server.yml')
```

**Causa**: O arquivo `metricbeat.yml` tem permissões de escrita para grupo e outros usuários, o que é rejeitado pelo Metricbeat por questões de segurança.

**Solução**:
```bash
# Ajustar as permissões do arquivo
sudo chmod go-w ./beats/metric/metricbeat.yml
sudo chmod go-w ./beats/heartbeat/heartbeat.yml
sudo chmod go-w ./apm/apm-server.yml
sudo chmod go-w ./nginx/filebeat.yml

# Parar e remover os containers
docker-compose down

# Subir o projeto novamente
docker-compose up -d
```

---

## Estrutura do Projeto

```
observabilidade/
│
├── docker-compose.yaml          # Configuração de serviços da infraestrutura de observabilidade
├── README.md                     # Este arquivo
│
├── elasticsearch_data/           # Volume persistente do Elasticsearch
│   └── nodes/                    # Dados indexados
│
├── apm/                          # Configuração APM Server
│   └── apm-server.yml            # Configuração do APM Server
│
├── beats/                        # Configuração dos Beat agents
│   ├── metric/                   # Metricbeat
│   │   └── metricbeat.yml        # Configuração de coleta de métricas
│   └── heartbeat/                # Heartbeat
│       └── heartbeat.yml         # Configuração de verificação de saúde
│
└── app/                          # Aplicação Django para teste de observabilidade
    ├── docker-compose.yaml       # Compose da aplicação (Django + PostgreSQL)
    ├── Dockerfile                # Imagem da aplicação Django
    ├── requirements.txt          # Dependências Python (com elastic-apm)
    ├── manage.py                 # CLI do Django
    ├── db.sqlite3                # Banco SQLite (para desenvolvimento)
    ├── nginx/                    # Configuração Nginx (proxy reverso)
    ├── .docker/                  # Volumes Docker
    ├── codeprogress/             # Aplicação Django
    └── exemplo/                  # Aplicativos de exemplo
```

---

## Próximos Passos

### 1. Executar a Aplicação de Teste

A pasta `app/` contém uma aplicação Django instrumentada com APM para gerar dados de observabilidade:

```bash
cd app
docker-compose up -d --build
```

Esta aplicação enviará dados para:
- **APM Server**: Transações e performance
- **Elasticsearch**: Através do APM Server
- Gerará **métricas** via Metricbeat
- Será **monitorada** por Heartbeat

### 2. Explorar Dados no Kibana

1. Acesse http://localhost:5601
2. Navegue para **"Analytics"** → **"APM"** para ver transações
3. Crie um índice pattern (`.metrics-*`, `apm-*`, etc.)
4. Explore os dados em **"Discover"**
5. Crie dashboards customizados
6. Configure alertas baseados em limiares

### 3. Gerar Tráfego na Aplicação

Para visualizar dados em tempo real:

```bash
# Fazer requisições contínuas
while true; do curl http://localhost:8000/ && sleep 1; done

# Ou acesse via navegador e clique em diferentes páginas
```

### 4. Configurar Metricbeat

Edite `beats/metric/metricbeat.yml` para:
- Adicionar módulos específicos (MySQL, MongoDB, PostgreSQL, etc.)
- Alterar frequência de coleta (padrão: 10s)
- Coletar métricas de hosts específicos
- Configurar processadores para enriquecer dados

### 5. Configurar Heartbeat

Edite `beats/heartbeat/heartbeat.yml` para:
- Adicionar endpoints adicionais a monitorar
- Configurar tipos de verificação (HTTP, TCP, ICMP, DNS)
- Definir intervalos de verificação
- Alertar sobre indisponibilidades

### 6. Instrumentar Suas Aplicações

Para suas próprias aplicações, adicione agentes APM:

**Java**:
```bash
java -javaagent:/path/to/elastic-apm-agent-1.x.x.jar \
  -Delastic.apm.server_urls=http://localhost:8200 \
  -Delastic.apm.service_name=meu-servico \
  -jar sua-aplicacao.jar
```

**Python**:
```python
import elasticapm
client = elasticapm.Client(
    service_name='meu-servico',
    server_url='http://localhost:8200'
)
```

**Node.js**:
```javascript
const apm = require('elastic-apm-node')
apm.start({
  serviceName: 'meu-servico',
  serverUrl: 'http://localhost:8200'
})
```

### 7. Criar Alertas Inteligentes

Configure alertas no Kibana para:
- Transações com latência acima de 1s
- Taxa de erro > 5%
- Indisponibilidade de serviços
- Uso de CPU/memória acima de 80%

### 8. Visualizações Avançadas

Crie dashboards com:
- Taxa de requisições por segundo (RPS)
- P50, P95, P99 latência
- Distribuição de erros
- Taxa de sucesso vs erro
- Comparativos de performance ao longo do tempo

---

## Recursos Adicionais

- [Documentação Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html)
- [Documentação Kibana](https://www.elastic.co/guide/en/kibana/current/index.html)
- [Documentação Metricbeat](https://www.elastic.co/guide/en/beats/metricbeat/current/index.html)
- [Documentação Heartbeat](https://www.elastic.co/guide/en/beats/heartbeat/current/index.html)
- [Documentação APM](https://www.elastic.co/guide/en/apm/current/index.html)

---

## Contribuições

Este é um projeto educacional. Sinta-se livre para:
- Modificar configurações para testar diferentes cenários
- Adicionar novos integrações de beats
- Criar dashboards personalizados
- Documentar seus aprendizados

---

## Licença

Este projeto de exemplo é fornecido como está para fins educacionais.

---

**Última atualização**: Janeiro de 2026

Para dúvidas ou problemas, consulte os logs dos containers com `docker-compose logs`.
