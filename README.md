<p align="center"><img src="assets/showcase/banner.svg" alt="TarifaSync — automação empresarial" width="100%"></p>

# TarifaSync

Desenvolvi esta aplicação desktop Windows para centralizar a consulta, a verificação e a organização de faturas de energia de múltiplas unidades consumidoras. Meu objetivo é reduzir tarefas repetitivas e preservar a associação correta entre unidade e documento.

| Versão auditada | Testes automatizados | Build Release | Distribuição |
| --- | --- | --- | --- |
| **1.0.5** | **517/517 aprovados** | **0 erros · 0 avisos** | Instalador e pacote verificados localmente |

Validação local de 26/11/2026, na tag `v1.0.5`. Ainda não confirmei a disponibilidade pública nem a distribuição efetiva do pacote.

## Demonstração

![Visão geral do TarifaSync](assets/showcase/screenshots/05-resultados-simulados.png)

*Interface WPF real em compilação isolada de demonstração, com quatro unidades fictícias e estados operacionais simulados. Sem conexão com o portal.*

<details><summary>Ver demonstração visual (17,5 segundos)</summary>

![Sequência de capturas da interface](assets/showcase/demo/tarifasync-demonstracao-offline.gif)

Sequência editorial das capturas; não representa uma execução autenticada nem mede a duração das operações.

</details>

## Problema e solução

A consulta de contas de múltiplas unidades exige alternar contextos, conferir vencimentos, baixar documentos e organizar os arquivos. O TarifaSync concentra essas operações em uma interface e mantém o login, CAPTCHA e 2FA sob controle do operador.

## Funcionalidades implementadas

- Sincronização e armazenamento local do catálogo de unidades consumidoras.
- Classificação da conta disponível em relação ao ciclo selecionado.
- Download individual e em lote sequencial, com resultado por unidade.
- Validação de contexto e identidade antes de associar documentos.
- Prevenção de sobrescrita e organização por ano e mês de vencimento.
- Cancelamento, tratamento de indisponibilidade e falhas técnicas.
- Perfil de navegador isolado, diagnóstico local e sanitização de registros.

## Arquitetura

```mermaid
flowchart LR
    U[Operador] --> W[WPF / apresentação]
    W --> C[Core / regras de domínio]
    W --> I[Infrastructure / integração]
    I --> C
    I --> B[Chrome / perfil isolado]
    B --> P[Portal da concessionária]
    I --> F[Armazenamento local / PDFs]
```

| Camada | Responsabilidade |
| --- | --- |
| Core | Catálogo, ciclo, elegibilidade, destino e validação básica do arquivo |
| Infrastructure | Selenium, HTTP na origem autenticada, persistência e diagnóstico |
| UI | WPF/XAML, operações assíncronas, progresso e cancelamento |
| Qualidade e entrega | MSTest, PowerShell e Inno Setup |

A integração combina navegador e HTTP na sessão autenticada, com revalidação de identidade e tratamento de falhas. A validação básica da assinatura do PDF não equivale à certificação de sua autenticidade ou conteúdo integral.

## Evidências e validação

Na auditoria local de 26/11/2026, a tag passou em 517 de 517 testes. Uma cópia com um teste adicional fora da tag passou em 518 de 518; essa contagem não é atribuída à versão congelada. A validação local também incluiu o instalador, o executável e o pacote de entrega.

Um ensaio offline exercitou o catálogo, a classificação de ciclo, a gravação de um arquivo de teste, a detecção de duplicata e o cancelamento antes da gravação. [Resultado do ensaio](assets/showcase/demo/ensaio-local.txt).

A integração autenticada e os tempos do portal pertencem ao QA histórico, não reexecutado nesta auditoria:

| Operação histórica | Tempo observado |
| --- | ---: |
| Fluxo completo | 2min26s–2min40s |
| Verificação de 7 unidades | ~60–70s |
| Download de 7 unidades | ~61s |
| Download individual | ~9s |

Registro esses tempos como resultados históricos; ainda não os reproduzi em um benchmark controlado.

## Tecnologias

C# · .NET Framework 4.8 · WPF/XAML · Selenium WebDriver · HTTP · JSON · MSTest · PowerShell · Inno Setup

## Estado atual e limites

A versão 1.0.5 está tagueada e empacotada. Implementei as fundações, integrações, interface, tratamento de falhas e empacotamento. Tenho evidências históricas de testes autenticados e instalação; ainda não confirmei a publicação do instalador. Agendamento, monitoramento automático e segregação multiempresa estão fora da V1. O aplicativo classifica a conta apresentada pelo portal, sem prometer busca arbitrária de faturas históricas.

[Detalhes da demonstração](docs/showcase/DEMONSTRACAO.md) · [Validação e métricas](docs/showcase/VALIDACAO.md)

## Sobre este repositório

Aqui compartilho a documentação de um projeto independente. Mantenho o código-fonte, as credenciais, os dados reais e os artefatos internos de distribuição privados. Não tenho vínculo institucional com a CPFL.

Desenvolvido por [Guilherme Sampaio](https://github.com/gsampaio-dev).
