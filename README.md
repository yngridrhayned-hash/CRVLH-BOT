# CRVLH BOT — Android (Termux)

Bot de grupos WhatsApp em Node.js usando a biblioteca comunitária Baileys.

## O que faz
- `¿menu` / `¿ajuda`
- `¿ban @pessoa` — remove participante (bot precisa ser admin)
- `¿apg` — responda a uma mensagem e envie o comando (bot precisa ser admin)
- `¿mute @pessoa` / `¿unmute @pessoa` — apaga mensagens de pessoas silenciadas enquanto o bot estiver ligado
- `¿topativos` — ranking de mensagens observadas desde a instalação
- `¿inativos` — membros sem mensagens observadas desde a instalação
- `¿off` / `¿on` — pausa/reativa comandos no grupo
- `¿abrir` / `¿fechar` — altera quem pode enviar mensagens (bot precisa ser admin)
- Boas-vindas e antispam básicos

## Instalação no Android
1. Instale **Termux** de uma fonte confiável, preferencialmente F-Droid ou GitHub oficial do Termux. Evite a versão antiga da Play Store.
2. Abra o Termux e execute:

```bash
pkg update -y && pkg upgrade -y
pkg install nodejs-lts git unzip -y
```

3. Extraia a pasta `CRVLH-BOT` para o armazenamento do celular. Se estiver em Downloads, execute:

```bash
termux-setup-storage
cd ~/storage/downloads/CRVLH-BOT
npm install
npm start
```

Se o ZIP for extraído em outra pasta, entre nela com `cd` antes de executar `npm install`.

4. Na primeira execução, o Termux pedirá o número com código do país (ex.: `55` + DDD + número). Digite-o no próprio Termux — não precisa enviar o número aqui. O terminal exibirá um código. No WhatsApp: **Configurações > Dispositivos conectados > Conectar dispositivo > Conectar com número de telefone** e digite o código. Se a opção de código não aparecer, use o QR mostrado no terminal com outra tela/aparelho.
5. Adicione o número conectado ao grupo e promova-o a **administrador** para permitir banir, apagar mensagens e abrir/fechar o grupo.

## Importante
- O bot usa uma biblioteca **não oficial** que automatiza o WhatsApp Web. Não é a API oficial da Meta; pode parar de funcionar após atualizações e o uso pode contrariar os termos do WhatsApp ou gerar restrições na conta. Use por sua conta e risco.
- O código de pareamento é gerado localmente no Termux. Nunca compartilhe esse código, QR ou a pasta `auth_info` com ninguém.
- O Termux precisa permanecer ativo e o Android pode encerrar o processo por economia de bateria. Desative a otimização de bateria para o Termux. O bot não fica online se o celular desligar ou perder internet.
- `mute` é uma limitação do bot, não um silenciamento nativo do WhatsApp: mensagens do usuário serão apagadas enquanto o bot estiver conectado e for administrador.
- `topativos` e `inativos` contam apenas mensagens observadas pelo bot depois que ele começou a funcionar; não recuperam atividade anterior.
- Os dados de sessão ficam em `auth_info/` e estatísticas em `data.json`. Não envie esses arquivos a ninguém.
- Use apenas em grupos onde você tem autorização. Não use para spam ou mensagens em massa.

## Desconectar
No WhatsApp, abra **Dispositivos conectados** e encerre a sessão CRVLH. Para apagar a sessão local, pare o bot (`Ctrl+C`) e remova `auth_info`:

```bash
rm -rf auth_info
```
