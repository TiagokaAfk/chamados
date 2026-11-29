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
| /Chamados?status=&prioridadeMinima=&texto=&ordem=&pagina= | Pages/Chamados/Index | Lista com filtros, ordenação e paginação (5 por página) |
| /Chamados/Editar/{id} | Pages/Chamados/Editar | Edição com concorrência otimista (versão no campo oculto) |
| /Erro/{codigo} | Pages/Erro | Páginas 404, 400 e erro genérico, só fora de /api |

## API JSON (movida para `/api` no Módulo 3)

| Rota | Função |
|---|---|
| `GET /api/chamados` | Lista com filtros |
| `GET /api/chamados/estatisticas` | Totais e tempo médio de resolução |
| `GET /api/chamados/{id}` | Um chamado |
| `POST /api/chamados` | Abre um chamado |
| `POST /api/chamados/{id}/atendimento` | Inicia o atendimento |
| GET /api/chamados?ordem= | Ordem: Prioridade, MaisRecentes, MaisAntigos ou Titulo |
| PUT /api/chamados/{id} | Edita com concorrência otimista (o corpo traz versaoEsperada; versão desatualizada responde 409) |

### Páginas Blazor (componentes Razor, Módulo 5)

| Rota | Componente | O que faz |
|---|---|---|
| `/atendimento` | `Components/Pages/Atendimento.razor` | Fila interativa (InteractiveServer): busca, iniciar, resolver e cancelar sem recarregar |
| `/modos` | `Components/Pages/Modos.razor` | O mesmo `Contador` renderizado de forma estática e interativa, lado a lado |

Razor Pages e Blazor convivem na mesma aplicação: `MapRazorPages()` e `MapRazorComponents<App>()` no `Program.cs`, o mesmo `site.css` e o mesmo `ChamadoServico`.

## Decisões
- .NET 10 (LTS) como alvo, com suporte até 14/11/2028.
- Solução no formato .slnx (padrão do SDK 10).
- Interface de repositório (`IChamadoRepositorio`): a implementação vai trocar, hoje em memória e no Módulo 7 com Entity Framework Core.
- `TimeProvider` injetado, para controlar o tempo nos testes (`RelogioFixo`).
- Casos de uso no Domain (`ChamadoServico`), sem camada Application por enquanto.
- Razor Pages para os formulários: uma página por tela, com o `PageModel` chamando só o `ChamadoServico`, nunca o repositório.
- Validação em duas camadas: Data Annotations no modelo do formulário (mensagem amigável, no servidor) e invariantes no domínio (palavra final). Os limites de tamanho são constantes do `Chamado`.
- Validação no cliente com jQuery Validation (arquivos em `wwwroot/lib`, versões fixas no `libman.json`); o servidor continua validando sempre.
- Concorrência otimista com número de versão: `Chamado.Versao` aumenta a cada alteração e quem edita informa a versão lida. No Módulo 7 o EF Core assume a conferência.
- Paginação no serviço, não na página: `ListarPaginaAsync` devolve `Pagina<T>`; quando o EF Core chegar, `Skip`/`Take` viram SQL sem mudar as páginas.
- Partial para o que só exibe, View Component para o que busca dados, Tag Helper para marcação repetida (`_CamposChamado`, `ResumoStatus`, `<selo>`).
- Páginas de status só fora de `/api`: `UseWhen` cria um ramo do pipeline para a API continuar respondendo JSON.
- API sob `/api` com `MapGroup` e um filtro único de exceções de domínio, para não disputar a rota `/Chamados` com as páginas.
- Blazor no mesmo projeto Web: as Razor Pages ficam com os formulários de cadastro; a fila de atendimento, que muda o tempo todo, vira um componente interativo no servidor (`InteractiveServer`). Nenhum projeto novo.
- Interatividade por página, não global: só `/atendimento` declara `@rendermode InteractiveServer`. O resto continua estático, sem conexão aberta com o servidor.
- Componente pede, página executa: `CartaoChamado` só avisa a página por `EventCallback<PedidoTransicao>`; quem chama o `ChamadoServico` e trata as exceções é `Atendimento.razor`.