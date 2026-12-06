# Unseen Servant — guia de instalação

**A IA mestra a sua mesa de D&D 5e no Foundry VTT, pelo Claude.** Versão 0.2.0.

> Teste fechado: só para quem recebeu este link do autor. Leia a [licença](LICENSE.md).

## O que você precisa ter

- **Foundry VTT** (versão 13 ou 14) com um mundo de **D&D 5e**.
- O aplicativo **Claude** (Claude Desktop), entrando com a sua conta do Claude. Você não precisa de chave de API.

## Passo 1 — No Foundry: instalar o módulo (uma vez só)

1. Na tela inicial do Foundry, abra a aba **Add-on Modules** (Módulos) e clique em **Install Module** (Instalar módulo).
2. No campo **Manifest URL**, no pé da janela, cole o link abaixo e clique em **Install**:

   ```
   https://github.com/CristianoAlchaar/unseen-servant-dist/releases/latest/download/module.json
   ```

3. Entre no seu mundo como **Gamemaster** (Mestre). Abra **Game Settings → Manage Modules** (Configurações do jogo →
   Gerenciar módulos), marque **Unseen Servant** e salve.

## Passo 2 — No Claude: escolha onde jogar

Você pode jogar pela aba **Chat** ou pela aba **Code** do aplicativo Claude. Se não sabe qual escolher, use a aba
**Chat**: é a mais simples.

### Jogar pela aba Chat

**Instalar (uma vez só):**

1. Baixe a extensão: [unseen-servant.mcpb](https://github.com/CristianoAlchaar/unseen-servant-dist/releases/latest/download/unseen-servant.mcpb).
2. No aplicativo Claude, abra **Configurações → Extensões** (Settings → Extensions).
3. Arraste o arquivo **unseen-servant.mcpb** para essa janela e clique em **Instalar** (Install).

**Jogar:**

1. Abra o Foundry e entre no mundo como **Gamemaster**. Deixe aberto enquanto jogam.
2. Na aba **Chat**, comece um chat novo e escreva: **vamos jogar D&D no Foundry**.
3. Na primeira vez, o Claude pede o **código de conexão**: no Foundry, clique no botão da **tomada** (Conectar IA) na
   barra de ferramentas da esquerda, depois em **Copiar código**, e cole no chat.
4. Quando o Claude pedir permissão para usar as ferramentas do Unseen Servant, clique em **Sempre permitir**.

### Jogar pela aba Code

**Instalar (uma vez só):**

1. Na aba **Code**, cole as duas linhas abaixo, uma de cada vez, apertando Enter depois de cada uma:

   ```
   /plugin marketplace add https://raw.githubusercontent.com/CristianoAlchaar/unseen-servant-dist/main/marketplace.json
   ```

   ```
   /plugin install unseen-servant@unseen-servant
   ```

2. Feche o aplicativo Claude e abra de novo.
3. Na aba **Code**, digite **`/unseen-servant:configurar`** e siga o que ele pedir. Ele instala o que faltar, libera as
   ferramentas do Unseen Servant e pede o **código de conexão** (botão da **tomada** no Foundry → **Copiar código**).

**Jogar:** com o Foundry aberto como Gamemaster, digite **`/unseen-servant:jogar`** na aba Code.

## Ver o mapa como jogador

Quer ver o mapa com os olhos do seu personagem? Abra outra janela do navegador em `http://localhost:30000` e entre com o
usuário do jogador. A janela do Gamemaster precisa continuar aberta.

## Atualizar

- **Foundry:** na aba Add-on Modules, clique em **Update** ao lado do Unseen Servant (ou **Update All**).
- **Aba Chat:** baixe o [unseen-servant.mcpb](https://github.com/CristianoAlchaar/unseen-servant-dist/releases/latest/download/unseen-servant.mcpb) de novo e arraste para Configurações → Extensões.
- **Aba Code:** digite `/plugin marketplace update unseen-servant`, depois `/plugin update unseen-servant@unseen-servant`,
  e feche e abra o aplicativo.

## Se algo der errado

- **O Claude diz que não tem as ferramentas do Unseen Servant:** confira se a extensão está ligada em Configurações →
  Extensões (aba Chat) ou digite `/unseen-servant:configurar` (aba Code). Se acabou de instalar, feche e abra o
  aplicativo.
- **A janela Conectar IA está vermelha:** o código mudou. Clique em **Copiar código** de novo e cole no Claude.
- **Outra coisa:** mande um print da tela para quem te passou este link.

## O chat dentro do Foundry (opcional)

O Unseen Servant também tem um chat dentro do próprio Foundry (botão do **chapéu de mago**). Esse chat usa uma chave de
API sua (Anthropic, OpenAI, Gemini ou OpenRouter), posta em Game Settings → Configure Settings → Unseen Servant. Pelo
aplicativo Claude você **não** precisa de chave.

---

Unseen Servant não é afiliado à Wizards of the Coast nem à Foundry Gaming. D&D e Dungeons & Dragons são marcas da
Wizards of the Coast.
