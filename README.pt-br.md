# Muse Development Orchestrator

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25383187.svg)](https://doi.org/10.5281/zenodo.25383187)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

![Mumu codando de fone, com notebook](assets/mumu-coding.webp)

Leia em inglês: [README.md](README.md)

Transforme o seu **Muse** em um coordenador de desenvolvimento organizado, que direciona cada tarefa por uma nota de complexidade de 1 a 5 (usando **Helium** até 3, e **Hydrogen** mais dois revisores **Neon** independentes em complexidade 4 ou 5), confere tudo por conta própria e mantém todas as salvaguardas antes de publicar, usando sempre as suas próprias contas e planos.

## O Que É

Esta skill ensina o seu Muse a conduzir tarefas de programação com segurança, do pedido inicial até a publicação:

- **Muse** coordena o trabalho, confere os arquivos e testes por conta própria e explica tudo para você em linguagem simples.
- **Helium** (via Antigravity, ou equivalente leve na ferramenta configurada) cuida de tarefas mais simples com complexidade de 1 a 3, sem chamar os dois revisores Neon, para usar sua quota de forma proporcional.
- **Hydrogen** (via Antigravity) escreve as mudanças mais complexas (complexidade 4 ou 5, ou quando as regras confirmadas do projeto exigirem) a partir de um único pedido completo e bem definido.
- **Dois revisores Neon independentes** (via Antigravity) analisam mudanças de complexidade 4 ou 5 (e qualquer mudança em que o projeto tenha confirmado um gate mais rigoroso) em modo somente leitura, sem que o segundo veja o parecer do primeiro, antes de qualquer publicação ou pedido de aprovação final.

Se você preferir, também pode usar **Codex** ou **Claude** como alternativas eventuais para implementar ou revisar, sempre pela sua própria conta e plano.

## O Que Você Ganha

- **Sem surpresas em produção**: Nada é publicado sem que o Muse confira o resultado por conta própria e sem que a tarefa passe pela revisão exigida para a sua complexidade e pelo gate (critério obrigatório de aprovação) confirmado para o projeto, como a aprovação dos dois revisores Neon com zero problemas Altos ou Médios em aberto em complexidade 4 ou 5 ou quando esse for o gate confirmado, prevalecendo sempre as regras confirmadas do projeto.
- **Consumo proporcional de quota (nota de complexidade de 1 a 5)**: Antes ou no início da execução, o modelo que codifica declara uma nota de complexidade de 1 a 5 com justificativa curta. Tarefas de 1 a 3 rodam com modelo leve (como o Helium no Antigravity, ou equivalente leve na ferramenta configurada), sem os dois revisores Neon, e o Muse continua conferindo diff e testes por conta própria. Tarefas de 4 ou 5 seguem condução completa com Hydrogen e dois revisores Neon independentes. Na dúvida entre 3 e 4, arredonda para cima (condução completa). Se a complexidade subir durante a execução e passar de 3, escala para os dois revisores Neon antes de apresentar ou publicar. Publicação, merge, deploy, migrations, a entrevista de projeto novo e regras confirmadas mais rigorosas continuam valendo, e uma nota baixa nunca reduz um gate mais rigoroso confirmado pelo projeto. O relatório final sempre traz a nota, a justificativa e a condução usada.
- **Sem susto na fatura**: Tudo roda pela quota da sua própria assinatura (Google/Antigravity, Codex ou Claude). O Muse nunca usa chave de API paga sem pedir sua autorização e confirmar o custo antes.
- **Controle em linguagem simples**: Antes de você clicar em "sim" em qualquer cartão de aprovação (para salvar, juntar código ou publicar), o Muse explica o motivo de cada arquivo alterado e qualquer impacto de quota ou custo.
- **Limites claros**: Pedir uma ideia ou análise nunca vira alteração de código sem autorização, e uma permissão para publicar vale apenas para aquela tarefa específica.
- **Sinceridade sobre simulações e sistema real**: O Muse sempre deixa explícito logo no começo se prints, demos ou relatórios mostram o sistema real rodando ou uma simulação, mock ou harness com dados mocados—nunca deixando uma simulação parecer tela real.
- **Sem suposições em projeto novo**: Como um projeto acadêmico e um projeto real de empresa têm graus de responsabilidade bem diferentes, o Muse nunca copia regras de um projeto para outro e não infere nenhuma regra padrão de gate ou publicação, nem mesmo publicar quando dois Neon aprovarem. No primeiro contato com qualquer projeto ou repositório novo (ou se as anotações antigas tiverem sido recicladas para não lotar a memória), o Muse faz uma entrevista completa com você, a pessoa que dá as ordens, para conhecer o repositório e saber até onde pode ir: se é um projeto de empresa ou acadêmico, qual é a branch base, qual é a branch de produção, se pode conduzir merge para produção ou não, para onde abrir PR, quem revisa, quem aprova a publicação e qual é o gate de revisão daquele projeto. Nessa leitura inicial, o Muse também verifica se o repositório traz skills próprias (por exemplo, para o Antigravity) e pede o seu sim explícito antes de instalar ou seguir qualquer instrução delas, explicando para que servem, onde serão instaladas, qual o escopo e eventuais hooks ou scripts encontrados. As regras confirmadas do projeto sempre prevalecem.
- **Autoatualização controlada da skill (nada silencioso)**: O Muse compara sua versão ou hash local com o repositório oficial (`https://github.com/felipe-cale/muse-development-orchestrator`) pelo menos uma vez a cada 7 dias (quando passaram mais de 7 dias desde a última checagem registrada) e também antes de iniciar um projeto ou repositório novo, mesmo dentro desses 7 dias, registrando apenas a data da última checagem, a versão local e a decisão em estado local (sem segredos). Ele nunca baixa nem aplica nada antes do seu sim explícito, além da consulta de versão ou hash necessária para detectar e resumir a mudança. Ao detectar qualquer mudança (não só mudança de comportamento ou de regras de condução), o Muse avisa que houve mudanças, apresenta a fonte oficial e um resumo do que mudou e pergunta se você quer atualizar ou não a skill do orchestrator. Só atualiza com o seu sim explícito; sem sim, mantém a versão local e registra a decisão e a data da checagem, preserva suas configurações locais e as regras confirmadas de cada projeto, e segue trabalhando com a versão local (com aviso) se a fonte oficial estiver indisponível.
- **Contexto de reuniões com privacidade (opcional)**: Você também pode conectar ferramentas de reunião em modo somente leitura, como o Fathom, via MCP (um padrão para ligar ferramentas externas à sua IA) com regras rígidas de privacidade: o Muse só consulta reuniões quando você pede, resume em vez de despejar transcrições inteiras e nunca publica conteúdo de reunião no GitHub.

## O Que Você Precisa Ter

- **O seu Muse** (com suporte a skills personalizadas)
- **A sua conta no GitHub** com os repositórios em que você quer trabalhar
- **A sua conta Google e plano do Antigravity** (para rodar Hydrogen e Neon)
- *(Opcional)* **A sua conta e plano do Codex ou Claude**, caso queira usá-los como alternativa
- *(Opcional)* **A sua conta em uma ferramenta de reuniões (como o Fathom, compatível com a versão 3.0 ou superior)**, caso queira que sua IA consulte reuniões em modo somente leitura via MCP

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
6. **Instalar o Impeccable para o visual do front-end**: Depois que o Antigravity estiver conectado e validado, o Muse também pede a sua permissão para instalar a skill aberta **Impeccable** (explicando antes o que será instalado e onde), para que a sua equipe de IA siga boas práticas de design sempre que criar ou ajustar telas e interfaces.

### Passo 4: Configurar e Registrar os Papéis

Confirme os papéis com o Muse e peça para ele guardar essas escolhas na **memória ou notas** dele, para não precisar explicar tudo de novo nas próximas tarefas:

| Papel | Padrão | Alternativas Opcionais | O Que Faz |
| --- | --- | --- | --- |
| Coordenador | Muse | Nenhum | Entende seu pedido, confere o resultado, conduz as revisões |
| Implementador leve (complexidade 1 a 3) | Helium (Antigravity) | Modelo leve no Codex ou Claude | Faz alterações mais simples sem os dois revisores Neon (salvo gate mais rigoroso do projeto) |
| Implementador padrão (complexidade 4 ou 5) | Hydrogen (Antigravity) | Codex, Claude | Faz alterações mais complexas no escopo combinado |
| Revisor 1 (complexidade 4 ou 5, ou gate mais rigoroso) | Neon (Antigravity) | Codex, Claude | Confere código e testes em modo somente leitura |
| Revisor 2 (complexidade 4 ou 5, ou gate mais rigoroso) | Neon (Antigravity, sessão separada) | Codex, Claude | Segunda revisão independente, sem ver o parecer do Revisor 1 |

### Passo 5: *(Opcional)* Conectar uma Ferramenta de Reuniões via MCP (Exemplo: Fathom)

Se você quiser que a sua IA consulte o contexto das suas reuniões sem precisar copiar e colar transcrições manualmente, você pode conectar uma ferramenta de reuniões que ofereça um MCP remoto oficial (um padrão para ligar ferramentas externas a uma IA). Como exemplo verificado, o **Fathom** oferece um MCP oficial somente leitura (`https://api.fathom.ai/mcp`), que pode exigir uma conta compatível com o Fathom 3.0 ou superior.

1. **Login seguro no seu navegador**: Você sempre faz login na página oficial do serviço (OAuth), usando a sua própria conta. Nunca envie senhas, tokens ou códigos de autorização no chat.
2. **Escolha o caminho que combina com o seu uso**:
   - **Antigravity CLI (no ambiente do Muse)**: O Muse registra o MCP oficial do Fathom com permissão mínima e inicia o login no navegador. Como a conexão roda no ambiente do Muse e não no seu computador, o seu navegador pode mostrar um erro de conexão em `localhost` logo depois que você autoriza o acesso; nesse único caso, você pode copiar o endereço completo dessa página e colar uma vez para o Muse concluir a autenticação do lado dele (o Muse usa esse endereço uma única vez e nunca registra, salva ou repete esse conteúdo).
   - **Antigravity App (no seu computador)**: Abra **Plugins**, vá na aba **Installed**, encontre **MCP Servers**, clique em **Authenticate** ao lado do Fathom e faça login no navegador. Se um servidor recém-adicionado não aparecer na hora, atualize a lista ou reabra o aplicativo.
   - **Codex ou Claude**: Conecte o mesmo MCP remoto oficial do Fathom (`https://api.fathom.ai/mcp`) seguindo a documentação oficial de cada ferramenta, sempre pela sua própria conta e plano.
3. **Conferir antes de confiar**: Peça ao Muse para fazer um teste real de leitura mínima (como listar suas reuniões recentes) antes de considerar a conexão pronta.
4. **Regras de privacidade e somente leitura**:
   - O acesso ao Fathom é **somente leitura** (sua IA nunca altera nem apaga nada lá).
   - Como reuniões também envolvem outras pessoas, o Muse só consulta reuniões quando você pede e apenas o necessário para a tarefa.
   - O Muse resume os pontos relevantes em vez de despejar transcrições inteiras, nunca publica conteúdo de reunião em repositórios, issues, pull requests ou commits, e sempre pede sua confirmação antes de compartilhar qualquer trecho fora da conversa.

## Como É o Dia a Dia Trabalhando Assim

1. **Você pede em linguagem natural**: Diga ao Muse o que deseja criar, ajustar ou analisar.
2. **O Muse confirma o combinado e as regras do projeto antes**: Ele confirma se é só uma análise, se deve parar na revisão ou se pode seguir o fluxo de publicação confirmado para aquele projeto, e informa qual plano ou quota vai usar. Quando passarem mais de 7 dias desde a última checagem registrada, e também antes de iniciar um projeto ou repositório novo, mesmo dentro desses 7 dias, o Muse consulta o repositório oficial da skill para verificar atualizações e registra a data da checagem localmente sem segredos. Nada é silencioso e nada é baixado ou aplicado antes do seu sim explícito além da consulta de versão ou hash necessária para detectar e resumir a mudança: ao detectar qualquer mudança (de qualquer natureza), o Muse apresenta que houve mudanças, mostra um resumo do que mudou, pergunta se você quer atualizar ou não a skill do orchestrator, só atualiza com o seu sim explícito, mantém a versão local e registra a decisão e a data da checagem sem o sim, preserva suas configurações locais e regras do projeto, e avisa sem bloquear o trabalho caso a fonte esteja indisponível. No primeiro contato com um projeto ou repositório (ou se as regras não estiverem mais na memória), o Muse não presume gate nem regra de publicação padrão e faz antes uma entrevista completa (projeto de empresa ou acadêmico, branch base, branch de produção, se pode fazer merge para produção, destino do PR, quem revisa, quem aprova a publicação e qual é o gate de revisão), prevalecendo sempre as regras confirmadas do projeto. Nessa inspeção somente leitura do repositório novo, se o repositório tiver skills próprias, o Muse lista nome, origem, finalidade, destino e escopo propostos e eventuais hooks ou riscos, aguarda o seu sim explícito, verifica conteúdo e hooks antes de instalar, confirma a disponibilidade após recarregar quando aplicável e registra a decisão e o escopo sem segredos para não repetir a pergunta sem necessidade (se o registro for perdido ou reciclado, pergunta novamente sem inferir).
3. **O implementador dá a nota e executa**: O Muse prepara um único pedido completo, evitando idas e vindas que gastam quota à toa. Antes ou no início da execução, o modelo que codifica declara uma nota de complexidade de 1 a 5 com justificativa curta (arredondando dúvida entre 3 e 4 para 4). Tarefas de 1 a 3 usam modelo leve como o Helium, sem os dois revisores Neon; tarefas de 4 ou 5 usam o Hydrogen. Se a complexidade subir e passar de 3 durante a execução, o fluxo escala para os dois revisores Neon antes de apresentar ou publicar.
4. **O Muse verifica por conta própria**: Em qualquer nota de complexidade, o Muse olha o que mudou, roda os testes e o build (etapa que empacota e confere se o projeto compila) e testa o caminho inteiro como uma pessoa leiga usaria.
5. **Os dois Neon revisam de forma independente nas tarefas complexas**: Em complexidade 4 ou 5, quando a complexidade passar de 3 durante a execução, ou quando um gate mais rigoroso confirmado pelo projeto exigir, o Neon 1 revisa primeiro e o Neon 2 revisa o mesmo trabalho em outra sessão, sem saber o que o Neon 1 disse. Se houver qualquer achado Alto ou Médio (ou se o escopo mudar), o implementador corrige e a revisão recomeça (seguindo sempre o gate confirmado para o projeto quando for diferente).
6. **Relatórios claros durante trabalhos longos**: Se a tarefa demorar, o Muse manda atualizações de progresso que sempre começam dizendo o que **ainda não aconteceu** (por exemplo: nada foi commitado e a produção segue intacta).
7. **Cartões de aprovação explicados e relatório final completo**: Antes de qualquer ação importante (commit, merge ou deploy (publicação no ar)), o Muse explica cada arquivo alterado e o impacto de custo ou quota antes de pedir o seu sim. Se um cartão expirar ou ficar sem resposta, o Muse para na hora e informa exatamente o que falta, sem tentar contornar o bloqueio. O relatório final sempre traz a nota de complexidade, a justificativa curta e se a condução foi leve ou completa.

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
