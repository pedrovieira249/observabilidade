FROM golang:1.16.0-stretch

WORKDIR /go/src
ENV PATH="/go/bin:${PATH}"
ENV CGO_ENABLED=0

# Baixa as dependências do módulo Go
COPY go.mod go.sum ./
RUN go mod download

# Copia o código da aplicação
COPY . .

# Executa a aplicação Go automaticamente
CMD ["go", "run", "main.go"]