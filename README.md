# TarifaSync

**Monitoramento e organização de contas de energia para múltiplas unidades consumidoras.**

TarifaSync é um aplicativo desktop para Windows desenvolvido para reduzir uma
rotina manual e repetitiva: acessar o portal da concessionária, localizar
unidades consumidoras, verificar contas disponíveis, baixar faturas e organizar
os arquivos.

O projeto está atualmente na fase final de preparação da versão 1.0.

![Visão geral do TarifaSync](assets/tarifasync-overview.png)

## O problema

Empresas que possuem várias unidades consumidoras podem precisar repetir diversas
vezes tarefas como:

- acessar o portal;
- alternar entre unidades;
- verificar contas disponíveis;
- conferir referência e vencimento;
- baixar arquivos;
- organizar PDFs;
- evitar downloads duplicados.

O TarifaSync centraliza esse processo em uma única interface.

## O que já funciona

| Recurso | Status |
| --- | --- |
| Identificação das unidades | Concluído |
| Sincronização com o portal | Concluído |
| Verificação das contas | Concluído |
| Identificação de contas disponíveis | Concluído |
| Identificação de ciclos anteriores e posteriores | Concluído |
| Tratamento de contas indisponíveis | Concluído |
| Download individual | Concluído |
| Download de várias faturas | Concluído |
| Prevenção de downloads duplicados | Concluído |
| Organização automática dos PDFs | Concluído |
| Cancelamento de operações | Concluído |
| Reaproveitamento da sessão autenticada | Concluído |

## Como funciona

O fluxo principal é simples:

```text
Login manual no portal
        ↓
Sincronização das unidades
        ↓
Verificação das contas
        ↓
Classificação dos resultados
        ↓
Download das faturas
        ↓
Organização automática dos arquivos
```

O login permanece sob controle do usuário. Depois da autenticação, o TarifaSync
executa as operações necessárias para consultar e organizar as contas das
unidades monitoradas.

## Interface

A interface principal apresenta de forma centralizada:

- unidades monitoradas;
- referência;
- vencimento;
- situação da conta;
- resultado do download;
- progresso das operações;
- detalhes da unidade selecionada.

## Roadmap

### Etapas concluídas

| Etapa | Entrega |
| --- | --- |
| 0 | Definição do produto e arquitetura |
| 1 | Ambiente de navegação isolado |
| 2 | Estudo e integração com o portal |
| 3 | Login, sessão e navegação |
| 4 | Sincronização das unidades |
| 5 | Verificação das contas |
| 6 | Download individual |
| 7 | Downloads de múltiplas unidades e prevenção de duplicatas |
| 8 | Interface e consolidação da experiência |
| 9 | Performance, estabilidade e validação completa |

**Status atual: Etapa 9 concluída.**

### Próximas etapas

| Etapa | Objetivo |
| --- | --- |
| 10 | Segurança, privacidade e robustez |
| 11 | Empacotamento, versionamento e instalador |
| 12 | QA final e Release 1.0 |

## Validação

O fluxo principal já foi testado em cenários reais envolvendo:

- início com sessão autenticada;
- início completamente deslogado;
- login manual;
- sincronização das unidades;
- verificação das contas;
- download individual;
- download em lote;
- contas indisponíveis;
- arquivos já existentes;
- cancelamento;
- repetição completa do fluxo.

### Testes automatizados

355 / 355 testes aprovados

Build Release:

- 0 erros
- 0 avisos

## Desempenho observado

| Operação | Tempo observado |
| --- | ---: |
| Fluxo completo | 2min26s – 2min40s |
| Verificação de 7 unidades | ~60–70s |
| Download das 7 unidades | ~61s |
| Download individual | ~9s |

Os tempos podem variar conforme a conexão com a internet e o tempo de resposta
do portal.

## Organização dos arquivos

Os PDFs são organizados automaticamente usando o padrão:

```text
DD.MM.AAAA - UC - APELIDO.pdf
```

Exemplo fictício:

```text
14.09.2026 - 000000000 - UNIDADE PRINCIPAL.pdf
```

Quando o arquivo já existe, o TarifaSync reconhece sua existência e evita criar
uma cópia duplicada.

## Tecnologias

O projeto utiliza principalmente:

- C#;
- .NET Framework 4.8;
- WPF;
- Selenium WebDriver;
- integração HTTP dentro da sessão autenticada;
- testes automatizados.

A arquitetura separa interface, regras de negócio e infraestrutura para permitir
a evolução gradual do produto.

## Arquitetura em alto nível

O navegador é utilizado onde a interação com o portal é necessária. Depois
disso, o TarifaSync utiliza um fluxo mais direto para consulta, validação e
download das informações.

```text
Usuário
   ↓
TarifaSync
   ↓
Sessão autenticada
   ↓
Seleção da unidade
   ↓
Consulta
   ↓
Validação
   ↓
Download e organização
```

Uma regra importante do projeto é nunca associar uma conta ou arquivo a uma
unidade sem validar sua identidade.

## Privacidade

O TarifaSync foi projetado como aplicativo local.

- configurações permanecem no computador;
- login é realizado manualmente;
- senha do portal não é armazenada pelo aplicativo;
- o navegador utilizado possui perfil separado;
- diagnósticos e dados locais estão sendo revisados antes da versão 1.0.

## Limitação atual

A versão atual foi desenvolvida inicialmente para um único contexto empresarial
por instalação. Suporte nativo a múltiplos clientes ou empresas está sendo
considerado para uma versão futura e não faz parte da V1.0.

## Estado atual

- Versão: V1 em desenvolvimento
- Etapa concluída: 9
- Próxima etapa: segurança, privacidade e robustez
- Release 1.0: em preparação

## Sobre este repositório

Este é o repositório público de apresentação do TarifaSync. O código-fonte
principal, integrações internas, dados reais, credenciais e arquivos de
diagnóstico permanecem privados.

Este espaço existe exclusivamente para apresentar:

- o produto;
- funcionalidades;
- evolução;
- arquitetura em alto nível;
- resultados de testes;
- roadmap.

TarifaSync é um aplicativo independente para monitoramento e organização de
faturas de energia. A integração com o portal da CPFL representa o suporte à
concessionária, não uma afiliação institucional.
