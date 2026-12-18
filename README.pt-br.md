# Muse Development Orchestrator para Muse

![Mumu codando de fone, com notebook](assets/mumu-coding.webp)

Leia em inglês: [README.md](README.md)

<!-- Descomente e adicione seu badge de DOI do Zenodo depois de conectar este repositório ao Zenodo e publicar uma release:
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.XXXXXXX.svg)](https://doi.org/10.5281/zenodo.XXXXXXX)
-->

Transforme o seu **Muse** em um coordenador de desenvolvimento organizado, que delega a implementação para o **Hydrogen**, confere tudo por conta própria e exige a aprovação de dois revisores **Neon** independentes antes de publicar, usando sempre as suas próprias contas e planos.

## O Que É

Esta skill ensina o seu Muse a conduzir tarefas de programação com segurança, do pedido inicial até a publicação:

- **Muse** coordena o trabalho, confere os arquivos e testes por conta própria e explica tudo para você em linguagem simples.
- **Hydrogen** (via Antigravity) escreve as mudanças a partir de um único pedido completo e bem definido.
- **Dois revisores Neon independentes** (via Antigravity) analisam o resultado em modo somente leitura, sem que o segundo veja o parecer do primeiro, antes de qualquer publicação ou pedido de aprovação final.

Se você preferir, também pode usar **Codex** ou **Claude** como alternativas eventuais para implementar ou revisar, sempre pela sua própria conta e plano.

## O Que Você Ganha

- **Sem surpresas em produção**: Nada é publicado sem que o Muse confira o resultado por conta própria e sem que os dois revisores Neon aprovem sem nenhum problema Alto ou Médio em aberto.
- **Sem susto na fatura**: Tudo roda pela quota da sua própria assinatura (Google/Antigravity, Codex ou Claude). O Muse nunca usa chave de API paga sem pedir sua autorização e confirmar o custo antes.
- **Controle em linguagem simples**: Antes de você clicar em "sim" em qualquer cartão de aprovação (para salvar, juntar código ou publicar), o Muse explica o motivo de cada arquivo alterado e qualquer impacto de quota ou custo.
- **Limites claros**: Pedir uma ideia ou análise nunca vira alteração de código sem autorização, e uma permissão para publicar vale apenas para aquela tarefa específica.

## O Que Você Precisa Ter

- **O seu Muse** (com suporte a skills personalizadas)
- **A sua conta no GitHub** com os repositórios em que você quer trabalhar
- **A sua conta Google e plano do Antigravity** (para rodar Hydrogen e Neon)
- *(Opcional)* **A sua conta e plano do Codex ou Claude**, caso queira usá-los como alternativa

## Instalação Completa Guiada

Siga estes passos para configurar o seu Muse do zero. O Muse só vai dizer que algo está conectado depois de verificar o estado real no ambiente, e se algum passo falhar repetidamente, ele vai oferecer uma alternativa prática em vez de reenviar o mesmo link.

### Passo 1: Instalar a Skill no Seu Muse

Você pode instalar de duas formas:

**Opção A: Pedir ao seu Muse para instalar para você**

Copie e cole esta mensagem para o seu Muse:

> Instale a skill `muse-development-orchestrator` do repositório `https://github.com/felipe-cale/muse-development-orchestrator` na minha pasta de skills personalizadas e me guie passo a passo para conectar meu GitHub, conectar o Antigravity pela minha conta e plano Google (sem chave de API), configurar o Hydrogen como implementador e dois revisores Neon independentes, e registrar essas escolhas na sua memória ou notas.

**Opção B: Copiar a pasta manualmente**

Baixe ou clone este repositório primeiro e depois copie a pasta da skill para o diretório de skills personalizadas do seu Muse:

```bash
git clone https://github.com/felipe-cale/muse-development-orchestrator.git
cp -r muse-development-orchestrator/skills/muse-development-orchestrator /caminho/para/seu-muse/skills/muse-development-orchestrator
```

Depois de instalada, o Muse passa a seguir o [SKILL.md](skills/muse-development-orchestrator/SKILL.md), o guia [Connecting Tools](skills/muse-development-orchestrator/references/connecting-tools.md) e os modelos em [templates/](skills/muse-development-orchestrator/templates/).

### Passo 2: Conectar Seu GitHub ao Muse

1. Autorize a conexão com o GitHub no Muse e instale o **aplicativo do Muse no GitHub** na sua conta, liberando acesso apenas aos repositórios que você escolher.
2. Por que o Muse pede essas permissões:
   - **Código (leitura e escrita)**: Para ler o projeto, conferir alterações e enviar commits (registros de alterações salvas) aprovados.
   - **Issues (leitura e escrita)**: Para ler tarefas e registrar atualizações quando você pedir.
   - **Pull requests (leitura e escrita)**: Para abrir pull requests (pedidos para incorporar alterações) e fazer merge (juntar o código aprovado ao projeto principal) depois da sua aprovação.
3. **Conferir antes de afirmar**: Peça ao Muse para verificar se ele já enxerga o repositório antes de seguir em frente.
4. **Se uma escrita falhar por permissão**: Confira primeiro a instalação do aplicativo do Muse no GitHub e a lista de repositórios selecionados antes de tentar reconectar. Nunca envie token, senha ou chave no chat.
5. **Segunda conexão opcional com o GitHub (`gh` com Gemini)**: Se a ferramenta GitHub CLI (`gh`) estiver disponível no ambiente do Muse, o Gemini também pode usá-la como segunda rota, complementar ao aplicativo do Muse no GitHub. Isso amplia as ferramentas disponíveis para criar e gerenciar repositórios, abrir e avaliar pull requests com comentários, acompanhar issues, publicar releases e verificar execuções de CI. O acesso é feito pelo link oficial de dispositivo no navegador (sem enviar token no chat) e exige sua aprovação explícita antes de qualquer ação pública, comentário ou revisão no GitHub, ou operação destrutiva.

### Passo 3: Conectar o Antigravity Pela Sua Conta e Plano

1. Peça ao Muse para instalar a **CLI do Antigravity** (ferramenta de linha de comando) no ambiente dele (ou siga a documentação oficial do Antigravity).
2. Faça login via **OAuth com a sua conta Google** (login oficial da sua conta, sem compartilhar senha nem chave de API), para que o Hydrogen e o Neon usem a quota do seu plano, e não uma API paga.
3. Confirme com o Muse que **nenhuma chave de API** está configurada em segundo plano.
4. **Permissões mínimas**: O Muse propõe e aplica as regras de `allow` e `deny` para você, restringindo o acesso à pasta do projeto e bloqueando ações perigosas, explicando tudo em linguagem simples antes de ativar. Você não precisa editar nenhum arquivo de permissão por conta própria, e o Muse nunca usa opções que pulem a checagem de permissões.
5. O Muse vai chamar o **Hydrogen** para implementar as mudanças e o **Neon** em modo somente leitura, em duas sessões separadas, para revisar.

### Passo 4: Configurar e Registrar os Papéis

Confirme os papéis com o Muse e peça para ele guardar essas escolhas na **memória ou notas** dele, para não precisar explicar tudo de novo nas próximas tarefas:

| Papel | Padrão | Alternativas Opcionais | O Que Faz |
| --- | --- | --- | --- |
| Coordenador | Muse | Nenhum | Entende seu pedido, confere o resultado, conduz as revisões |
| Implementador | Hydrogen (Antigravity) | Codex, Claude | Faz as alterações no escopo combinado |
| Revisor 1 | Neon (Antigravity) | Codex, Claude | Confere código e testes em modo somente leitura |
| Revisor 2 | Neon (Antigravity, sessão separada) | Codex, Claude | Segunda revisão independente, sem ver o parecer do Revisor 1 |

## Como É o Dia a Dia Trabalhando Assim

1. **Você pede em linguagem natural**: Diga ao Muse o que deseja criar, ajustar ou analisar.
2. **O Muse confirma o combinado antes**: Ele confirma se é só uma análise, se deve parar na revisão ou se pode publicar caso os dois revisores aprovem, e informa qual plano ou quota vai usar.
3. **O Hydrogen implementa**: O Muse prepara um único pedido completo para o Hydrogen, evitando idas e vindas que gastam quota à toa.
4. **O Muse verifica por conta própria**: Antes de chamar os revisores, o Muse olha o que mudou, roda os testes e o build (etapa que empacota e confere se o projeto compila) e testa o caminho inteiro como uma pessoa leiga usaria.
5. **Os dois Neon revisam de forma independente**: O Neon 1 revisa primeiro. Depois, o Neon 2 revisa o mesmo trabalho em outra sessão, sem saber o que o Neon 1 disse. Se houver qualquer achado Alto ou Médio (ou se o escopo mudar), o Hydrogen corrige e a revisão recomeça.
6. **Relatórios claros durante trabalhos longos**: Se a tarefa demorar, o Muse manda atualizações de progresso que sempre começam dizendo o que **ainda não aconteceu** (por exemplo: nada foi commitado e a produção segue intacta).
7. **Cartões de aprovação explicados**: Antes de qualquer ação importante (commit, merge ou deploy (publicação no ar)), o Muse explica cada arquivo alterado e o impacto de custo ou quota antes de pedir o seu sim. Se um cartão expirar ou ficar sem resposta, o Muse para na hora e informa exatamente o que falta, sem tentar contornar o bloqueio.

## Estrutura do Repositório

```text
muse-development-orchestrator/
  README.md
  README.pt-br.md
  LICENSE
  CITATION.cff
  .zenodo.json
  assets/
    mumu-coding.webp
  skills/
    muse-development-orchestrator/
      SKILL.md
      references/
        connecting-tools.md
      templates/
        implementer-handover.md
        reviewer-prompt.md
        progress-report.md
        final-report.md
```

## Citação

Se você utilizar ou adaptar esta metodologia, cite usando o arquivo [CITATION.cff](CITATION.cff).

O DOI do Zenodo é gerado automaticamente quando o dono do repositório conecta este repositório ao Zenodo (usando os metadados de [.zenodo.json](.zenodo.json)) e cria uma release. Após publicar a primeira release, cole o badge do DOI gerado no trecho comentado no topo deste arquivo.

## Licença

Distribuído sob a [Licença MIT](LICENSE).
