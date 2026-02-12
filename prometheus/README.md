# Ambiente de Monitoramento com Prometheus

Este projeto configura um ambiente Docker completo para monitoramento e observabilidade utilizando Prometheus, Grafana, cAdvisor e uma aplicação Go de exemplo.

## 📋 Sobre as Ferramentas

### Prometheus
**Prometheus** é um sistema de monitoramento e alerta de código aberto que coleta e armazena métricas como séries temporais. Ele faz "scraping" (coleta) de métricas HTTP de endpoints configurados em intervalos definidos, avalia expressões de regras, exibe resultados e pode disparar alertas quando condições específicas são observadas.

- **Porta:** 9090
- **Interface:** http://localhost:9090
- **Configuração:** `prometheus.yml`

### Grafana
**Grafana** é uma plataforma de visualização e análise de dados que permite criar dashboards interativos e gráficos a partir de diversas fontes de dados, incluindo Prometheus. É ideal para criar painéis de monitoramento customizados e visualizar métricas de forma intuitiva.

- **Porta:** 3000
- **Interface:** http://localhost:3000
- **Credenciais padrão:** admin/admin
- **Dados persistentes:** `grafana-data/`

### cAdvisor
**cAdvisor (Container Advisor)** é uma ferramenta que fornece informações sobre o uso de recursos e desempenho de containers em execução. Ele coleta, agrega, processa e exporta informações sobre containers ativos, incluindo CPU, memória, sistema de arquivos e uso de rede.

- **Porta:** 8080
- **Interface:** http://localhost:8080
- **Dependência:** Redis

### Aplicação Go (goapp)
Aplicação de exemplo em Go que expõe métricas customizadas do Prometheus:
- **Métricas expostas:**
  - `goapp_online_users`: Gauge simulando usuários online
  - `goapp_http_requests_total`: Contador de requisições HTTP
  - `goapp_http_request_duration`: Histograma de duração das requisições
- **Endpoints:**
  - `/` - Página inicial
  - `/contact` - Página de contato
  - `/metrics` - Endpoint de métricas do Prometheus 
- **Porta:** 8181

## 🚀 Como Usar

### Iniciar o ambiente
```bash
docker-compose up -d
```

Todos os serviços serão iniciados automaticamente, incluindo a aplicação Go que agora executa sem necessidade de intervenção manual.

### Acessar os serviços

- **Prometheus:** http://localhost:9090
  - Verifique os targets em http://localhost:9090/targets
  - Todos devem estar com status "UP"

- **Grafana:** http://localhost:3000
  - Configure o Prometheus como data source: http://prometheus:9090

- **cAdvisor:** http://localhost:8080

- **Aplicação Go:** http://localhost:8181
  - Métricas: http://localhost:8181/metrics

### Parar o ambiente
```bash
docker-compose down
```

## 📊 Jobs Configurados no Prometheus

O arquivo `prometheus.yml` define 3 jobs de monitoramento:

1. **prometheus** - Monitora o próprio Prometheus (self-monitoring)
   - Target: `localhost:9090`
   - Interval: 5s

2. **cadvisor** - Monitora containers via cAdvisor
   - Target: `cadvisor:8080`
   - Interval: 5s

3. **goapp** - Monitora a aplicação Go
   - Target: `app:8181`
   - Interval: 5s

## 🔧 Estrutura do Projeto

```
.
├── docker-compose.yaml    # Orquestração dos serviços
├── Dockerfile             # Imagem da aplicação Go
├── prometheus.yml         # Configuração do Prometheus
├── main.go                # Aplicação Go com métricas
├── go.mod                 # Dependências Go
└── grafana-data/          # Dados persistentes do Grafana
```

## 📝 Notas

- O ambiente está configurado para o timezone `America/Sao_Paulo`
- O cAdvisor requer acesso ao Docker socket para monitorar containers
- A aplicação Go simula latências aleatórias para demonstrar as métricas de duração
- Os dados do Grafana são persistidos no diretório `grafana-data/`

## 🛠️ Troubleshooting

Se algum target não aparecer como "UP" no Prometheus:
1. Verifique se todos os containers estão rodando: `docker-compose ps`
2. Verifique os logs: `docker-compose logs [serviço]`
3. Confirme que as portas não estão em conflito

Para reiniciar apenas um serviço específico:
```bash
docker-compose restart [nome-do-serviço]
```
