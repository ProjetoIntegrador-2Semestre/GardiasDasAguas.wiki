Um guia simples para o projeto rodar localmente

# Requisitos
Para que o projeto rode sem maiores problemas é necessario ter um conjunto de ferramentas instaladas na maquina:

- [next.js](https://nextjs.org/) 
- [Node.js 18.x ou Superior](https://nodejs.org/pt)
- [.Net SDK 8.X ou Superior](https://dotnet.microsoft.com/en-us/download)
- [PostgreSQL 14.x ou Superior](https://www.postgresql.org/)
- [npm 11.x ou superior](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)

# Front-end

Para rodar o front-end, baixe o repositorio localmente:
```git bash
git clone https://github.com/ProjetoIntegrador-2Semestre/GardiasDasAguas.git
```

Entre na pasta **frontend-gda**:
```git bash
cd frontend-gda
```

Instalar dependências


```git bash
npm install
```

Rode o frontend localmente:
```git bash
npm run dev
```

Isso ira baixar todas as dependencias do front e rodar em localhost.



# Back-end

## Criar o Banco de Dados

Abra o terminal do PostgreSQL (psql) ou use uma ferramenta como pgAdmin:

```
CREATE DATABASE guardioesdasaguas;
```

Configurar String de Conexão

## Edite o arquivo backend-gda/BackEndAPI/appsettings.json:

```
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Port=5432;Database=guardioesdasaguas;Username=postgres;Password=SUA_SENHA_AQUI"
  }
}
```

⚠️ IMPORTANTE: Substitua SUA_SENHA_AQUI pela senha do seu PostgreSQL.

# Configuração do Backend

## Navegar até a pasta do backend

```
cd backend-gda/BackEndAPI
```

## Restaurar dependências

``
dotnet restore
``

Aplicar Migrations (Criar tabelas no banco)

```
dotnet ef database update
```

Compilar o projeto

```
dotnet build
```

Executar o backend

```
dotnet run
```

O backend estará rodando em https://localhost:5269 e http://localhost:5268

Swagger: Acesse https://localhost:5269/swagger para testar a API
