# Chamados

Sistema de chamados (ordens de serviço), projeto integrador do curso de Desenvolvimento Web e Multiplataforma com .NET.

## Requisitos
- .NET SDK 10.0.404 (fixado em `global.json`)

## Como executar
    dotnet build
    dotnet run --project src/Chamados.Web
    dotnet test

## Páginas (Razor Pages)

| Rota | Página | O que faz |
|---|---|---|
| `/` | `Pages/Index` | Painel com totais por status |
| `/Chamados` | `Pages/Chamados/Index` | Lista com filtros (`?status=&prioridadeMinima=&texto=`) |
| `/Chamados/Novo` | `Pages/Chamados/Novo` | Formulário de abertura, com validação e Post/Redirect/Get |
| `/Chamados/Detalhes/{id}` | `Pages/Chamados/Detalhes` | Detalhe, histórico e ações Iniciar, Resolver e Cancelar |
| `/Erro` | `Pages/Erro` | Página de erro genérica, usada fora de Development |

## API JSON (movida para `/api` no Módulo 3)

| Rota | Função |
|---|---|
| `GET /api/chamados` | Lista com filtros |
| `GET /api/chamados/estatisticas` | Totais e tempo médio de resolução |
| `GET /api/chamados/{id}` | Um chamado |
| `POST /api/chamados` | Abre um chamado |
| `POST /api/chamados/{id}/atendimento` | Inicia o atendimento |

## Decisões
- .NET 10 (LTS) como alvo, com suporte até 14/11/2028.
- Solução no formato .slnx (padrão do SDK 10).
- Interface de repositório (`IChamadoRepositorio`): a implementação vai trocar, hoje em memória e no Módulo 7 com Entity Framework Core.
- `TimeProvider` injetado, para controlar o tempo nos testes (`RelogioFixo`).
- Casos de uso no Domain (`ChamadoServico`), sem camada Application por enquanto.
- Razor Pages para os formulários: uma página por tela, com o `PageModel` chamando só o `ChamadoServico`, nunca o repositório.
- Validação em duas camadas: Data Annotations no modelo do formulário (mensagem amigável, no servidor) e invariantes no domínio (palavra final). Os limites de tamanho são constantes do `Chamado`.
- Sem validação no cliente por enquanto: nenhuma biblioteca JavaScript, o servidor valida sempre.
- API sob `/api` com `MapGroup` e um filtro único de exceções de domínio, para não disputar a rota `/Chamados` com as páginas.