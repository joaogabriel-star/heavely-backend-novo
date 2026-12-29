# Heavenly — API

API do sistema de gestão de ledores e fiscais de prova, criado para uma necessidade real da Heavenly International School.

Front-end: [heavely-frontend-novo](https://github.com/joaogabriel-star/heavely-frontend-novo)

## Funcionalidades

- Cadastro de ledores, fiscais e administradores, com aprovação da coordenação antes do primeiro acesso
- Login com JWT, senhas com BCrypt e autorização por perfil
- Recuperação de senha por e-mail
- Eventos de prova, inscrição e distribuição em salas
- Registro de entrada e saída por QR Code, com token válido apenas no dia do evento
- Registro de ocorrências
- Relatórios e nota fiscal agregada em PDF
- Upload de diploma e nada consta

## Stack

ASP.NET Core (.NET 10) · Entity Framework Core · PostgreSQL · JWT · QuestPDF · Cloudinary · SendGrid · Swagger

## Como rodar

Pré-requisitos: .NET 10 SDK e um banco PostgreSQL com o schema do projeto.

Crie o `appsettings.Development.json` (não versionado) com:

| Chave | Para que serve |
|---|---|
| `ConnectionStrings:DefaultConnection` | Banco PostgreSQL |
| `Jwt:Key` | Assinatura do token |
| `Jwt:ExpiracaoHoras` | Validade do token |
| `Ponto:QrSecret` | Segredo usado no token do QR Code |
| `Cloudinary:CloudName`, `ApiKey`, `ApiSecret` | Upload de documentos |
| `SendGrid:ApiKey`, `FromEmail`, `FromName` | Envio de e-mails |
| `App:FrontendUrl`, `App:BackendUrl` | Endereços usados nos e-mails |

```bash
dotnet run
```

Em desenvolvimento, o Swagger fica em `/swagger`. Em produção, defina `CORS_ORIGIN` com a URL do front-end.

## Principais rotas

| Rota | Área |
|---|---|
| `/api/auth` | Cadastro, login e senha |
| `/api/usuarios` | Perfil e aprovação de contas |
| `/api/eventos` | Eventos |
| `/api/alocacoes` | Inscrições e salas |
| `/api/ponto` | QR Code, entrada, saída e histórico |
| `/api/relatorios` e `/api/nota-fiscal` | PDFs |

## Autor

[João Gabriel de Souza](https://github.com/joaogabriel-star)
