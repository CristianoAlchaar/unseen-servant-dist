# Unseen Servant — guia de instalação

**A IA mestra a sua mesa de D&D 5e no Foundry VTT, pelo Claude Code.** Versão 0.1.0.

> Teste fechado: só para quem recebeu este link do autor. Leia a [licença](LICENSE.md).

## O que você precisa ter

- **Foundry VTT** (versão 13 ou 14) com um mundo de **D&D 5e**.
- **Claude Code** instalado, entrando com a sua conta do Claude.

## Instalar (uma vez só, uns 10 minutos)

### 1. No Foundry: instalar o módulo

1. Na tela inicial do Foundry, abra a aba **Add-on Modules** (Módulos) e clique em **Install Module** (Instalar módulo).
2. No campo **Manifest URL**, no pé da janela, cole o link abaixo e clique em **Install**:

   ```
   https://github.com/CristianoAlchaar/unseen-servant-dist/releases/latest/download/module.json
   ```

3. Entre no seu mundo como **Gamemaster** (Mestre). Abra **Game Settings → Manage Modules** (Configurações do jogo →
   Gerenciar módulos), marque **Unseen Servant** e salve.

### 2. No Claude Code: instalar o plugin

Abra o Claude Code e cole as duas linhas abaixo, uma de cada vez, apertando Enter depois de cada uma:

```
/plugin marketplace add https://raw.githubusercontent.com/CristianoAlchaar/unseen-servant-dist/main/marketplace.json
```

```
/plugin install unseen-servant@unseen-servant
```

Depois **feche o Claude Code e abra de novo**.

### 3. Conectar (o Claude faz por você)

1. No Claude Code, digite **`/unseen-servant:configurar`** e siga o que ele pedir. Ele vai:
   - instalar o **Node.js** (um programa gratuito que o Unseen Servant usa), se faltar e você deixar;
   - pedir para **liberar as ferramentas** do Unseen Servant, uma vez só;
   - pedir o **código de conexão**.
2. Para pegar o código: no Foundry, como Mestre, clique no botão da **tomada** (Conectar IA) na barra de ferramentas da
   esquerda, depois em **Copiar código**, e cole no Claude Code.
3. Quando a janela **Conectar IA** ficar **verde**, está pronto.

## Jogar

1. Abra o Foundry e entre no mundo como **Gamemaster**. Deixe aberto enquanto jogam.
2. Quer ver o mapa como jogador? Abra outra janela do navegador em `http://localhost:30000` e entre com o usuário do
   seu personagem.
3. No Claude Code, digite **`/unseen-servant:jogar`**. A IA lê o mundo e começa a mestrar. Na primeira vez ela pergunta
   qual é o seu personagem e qual aventura vocês vão jogar.

## Atualizar

- **Foundry:** na aba Add-on Modules, clique em **Update** ao lado do Unseen Servant (ou **Update All**).
- **Claude Code:** digite `/plugin marketplace update unseen-servant`, depois
  `/plugin update unseen-servant@unseen-servant`, e feche e abra o Claude Code.

## Se algo der errado

- **O Claude diz que não acha as ferramentas do Unseen Servant:** feche e abra o Claude Code e digite
  `/unseen-servant:configurar`.
- **A janela Conectar IA está vermelha:** o código mudou. Copie de novo e digite `/unseen-servant:configurar`.
- **O Claude pede permissão a cada passo:** digite `/unseen-servant:configurar` de novo, para liberar as ferramentas.
- **Outra coisa:** mande um print da tela para quem te passou este link.

## O chat dentro do Foundry (opcional)

O Unseen Servant também tem um chat dentro do próprio Foundry (botão do **chapéu de mago**). Esse chat usa uma chave de
API sua (Anthropic, OpenAI, Gemini ou OpenRouter), posta em Game Settings → Configure Settings → Unseen Servant. Pelo
Claude Code você **não** precisa de chave.

---

Unseen Servant não é afiliado à Wizards of the Coast nem à Foundry Gaming. D&D e Dungeons & Dragons são marcas da
Wizards of the Coast.
