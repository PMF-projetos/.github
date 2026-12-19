<div align="center">

<img src="https://avatars.githubusercontent.com/u/359869034?v=4&s=208" alt="PMF Projetos" width="104" />

# PMF Projetos

**Tecnologia feita por quem atende a TI da Prefeitura de Florianópolis, para o dia a dia do serviço público.** Uma base de conhecimento com assistente de IA, a formatação das estações pela rede em cerca de 3 minutos de técnico, a automação do clima e dos aparelhos do escritório e um diagnóstico de rede que não guarda nada.

[![HelpDTI](https://img.shields.io/badge/HelpDTI-helpdti.com.br-1E4FBF?style=for-the-badge)](https://www.helpdti.com.br)
[![Provisionamento](https://img.shields.io/badge/Provisionamento-FOG_Project_%C2%B7_PXE-0F766E?style=for-the-badge)](https://painel-provisionamento-pmf.vercel.app)
[![Clima](https://img.shields.io/badge/Clima-zynio.com.br-111827?style=for-the-badge)](https://zynio.com.br)
[![Raio-X](https://img.shields.io/badge/Raio--X-diagn%C3%B3stico-3a6475?style=for-the-badge)](https://raiox-plum.vercel.app)

[O que fazemos](#o-que-fazemos) · [Em números](#em-números) · [Projetos](#projetos) · [Arquitetura](#arquitetura) · [Stack](#stack) · [Repositórios](#repositórios) · [Como trabalhamos](#como-trabalhamos)

</div>

---

### O que fazemos

Cada projeto nasceu de uma dor concreta do atendimento de TI: o conhecimento que mora na cabeça de poucas pessoas,
a formatação de máquina que toma horas, o escritório com aparelhos que ninguém controla e o chamado que começa com
"qual é o seu IP?".

| Conhecimento | Estações | Escritório e rede |
|---|---|---|
| Procedimentos escritos, versionados e pesquisáveis | Boot pela rede (PXE) com o FOG Project, sem pendrive | Ar-condicionado, luzes, cafeteira, persianas e fechadura num painel só |
| Assistente de IA que responde **só** com o que está documentado | Imagem do Windows com Sysprep e drivers por modelo | Comando pelo navegador, celular, computador, Telegram, Alexa e Google Home |
| Prática guiada, ranking e chamados da equipe | Nome, ingresso no Active Directory e programas aplicados sozinhos | IP público, sistema e hardware de quem acessa, lidos pelo navegador |
| Relatórios, tarefas e passkeys para a equipe | Painel web e roteiro de bancada para o técnico | Diagnóstico da rede local com um comando, sem instalar nada |

### Em números

| | |
|---|---|
| **108** procedimentos publicados no HelpDTI, em **16** categorias | **1.597** perguntas frequentes respondidas |
| **~3 min** de técnico por máquina formatada (antes: 1h30 a 3h) | **51** scripts de provisionamento (22 em Bash, 29 em PowerShell) |
| **665** operações na API do Clima Escritório | **2.036** comandos no bot do Telegram do Clima |
| **164** tabelas no Postgres, todas com RLS (HelpDTI e Clima) | **0** dados guardados pelo Raio-X: a leitura é entregue uma vez e apagada |

### Projetos

| Projeto | Para quem | O que resolve |
|---|---|---|
| **HelpDTI** | equipe de TI | a memória técnica da equipe num lugar só: quando quem sabe sai de férias, o procedimento continua escrito e o assistente responde |
| **Servidor de Provisionamento** | técnicos de campo | o técnico liga a máquina, escolhe o boot pela rede e informa o patrimônio; o resto acontece sozinho |
| **Clima Escritório** | quem trabalha no escritório | grava os sinais do controle remoto de cada ar e os reenvia por um transmissor Wi-Fi de infravermelho; os outros aparelhos entram pela nuvem Smart Life ou por placa própria |
| **Raio-X** | atendimento | em cerca de 3 segundos mostra IP, sistema e hardware de quem pediu ajuda, com o limite de cada informação explicado na tela |

### Arquitetura

```mermaid
flowchart LR
  subgraph SG1["Equipe de TI"]
    T["Técnico"]
    U["Servidor público"]
  end
  subgraph SG2["Rede da Prefeitura"]
    FOG["Servidor FOG<br/>PXE / iPXE"] --> EST["Estações Windows<br/>Sysprep + AD"]
    AG["Agente local<br/>Clima Escritório"] --> IR["Transmissor IR<br/>e aparelhos"]
  end
  subgraph SG3["Nuvem"]
    H["HelpDTI<br/>React + Vite"] --> SB[("Supabase<br/>Postgres com RLS")]
    H --> IA["Assistente de IA<br/>só com o que está documentado"]
    C["API do Clima<br/>Vercel"] --> SB
    R["Raio-X<br/>Next.js"]
    P["Painel de provisionamento"]
  end
  T --> H
  T --> P --> FOG
  U --> C --> AG
  U --> R
```

### Stack

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

### Repositórios

#### Projetos

Os repositórios são privados e de uso interno. Cada um é um espelho com CI/CD do repositório de desenvolvimento: o trabalho acontece lá e chega aqui pela automação.

| Repositório | O que tem | Acesso |
|---|---|---|
| [sistema-aprendizado](https://github.com/PMF-projetos/sistema-aprendizado) | HelpDTI: base de conhecimento da equipe de TI da Prefeitura Municipal de Florianópolis, com procedimentos, assistente de IA que responde só com o que está documentado, prática guiada e chamados. Espelho de estevam5s/sistema-aprendizado com CI/CD. | privado · [site](https://www.helpdti.com.br) |
| [servidor-provisionamento-pmf](https://github.com/PMF-projetos/servidor-provisionamento-pmf) | Provisionamento das estações da Prefeitura de Florianópolis por boot PXE com FOG Project: imagem do Windows com Sysprep, drivers por modelo, ingresso no Active Directory, painel e site. Espelho de estevam5s/servidor-provisionamento-pmf com CI/CD. | privado · [site](https://painel-provisionamento-pmf.vercel.app) |
| [clima-casa](https://github.com/PMF-projetos/clima-casa) | Clima Escritório (zynio): ar-condicionado, luzes, cafeteira, persianas e fechadura do escritório num painel só, pelo navegador, celular, Alexa e Google Home. Espelho de estevam5s/clima-casa com CI; não faça push direto aqui. | privado |
| [raiox](https://github.com/PMF-projetos/raiox) | Raio-X: mostra o IP público, o sistema operacional e a rede de quem acessa, lidos pelo navegador e sem guardar nada. Espelho de estevam5s/raiox com CI/CD e deploy na Vercel. | privado · [site](https://raiox-plum.vercel.app) |

### Como trabalhamos

- **Espelho, não origem.** Não faça push direto nestes repositórios: a CI copia do repositório de desenvolvimento e
  roda build e testes a cada mudança.
- **Dado de servidor e de rede fica fora.** Nada de nome, matrícula, IP interno ou dado de rede em commit, issue ou print.
- **IA presa à documentação.** O assistente do HelpDTI responde só com o que está escrito; o que não está vira tarefa
  para documentar.
- **Pronto para quem continua.** Cada repositório traz um `CLAUDE.md` com convenções, armadilhas conhecidas e o que
  não fazer, para pessoas e agentes de IA.
- **pt-BR em tudo**, da interface ao commit.

Projeto independente da equipe; não é um canal oficial de comunicação da Prefeitura Municipal de Florianópolis.

### Contato

[helpdti.com.br](https://www.helpdti.com.br) · [estevamsouza.com.br](https://estevamsouza.com.br) · [GitHub @estevam5s](https://github.com/estevam5s) · [contato@estevamsouza.com.br](mailto:contato@estevamsouza.com.br)

<sub>© Estevam Souza · PMF Projetos</sub>
