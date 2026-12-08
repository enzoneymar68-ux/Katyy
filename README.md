# KatCord

KatCord é um aplicativo web de comunidades e conversas, com interface responsiva para computador e celular. O projeto usa Supabase para autenticação e banco de dados.

## O que já está implementado
- Interface escura adaptável para PC e celular.
- Cadastro e login por e-mail.
- Chat de texto com atualização em tempo real.
- Três canais públicos iniciais na comunidade principal.
- Conversas privadas com mensagens em tempo real.
- Envio de imagens, PDFs e arquivos de texto de até 10 MB em canais e conversas privadas.
- Criação de servidores e canal geral automático.
- Convites para outras pessoas entrarem em servidores.
- Criação de canais de texto em servidores próprios.
- Gerenciamento inicial de cargos (admin, moderador e membro) pelo dono do servidor.
- Busca de perfis por nome de usuário, pedidos de amizade com aceitação e conversas privadas.
- Estrutura de dados para pedidos de amizade e perfis.
- Políticas de acesso ao banco com Row Level Security (RLS).
- PWA: instalação pelo navegador e cache básico da interface.

## Publicar gratuitamente
1. Abra **Settings → Pages** no repositório.
2. Em **Build and deployment**, escolha **Deploy from a branch**.
3. Selecione a branch `main` e a pasta `/(root)`, depois salve.
4. Aguarde o GitHub gerar o endereço Pages. O projeto precisa ser publicado em HTTPS para login e instalação PWA funcionarem corretamente.

## Configurar Supabase (obrigatório para login e chat)
1. Crie um projeto em https://supabase.com/.
2. Abra o **SQL Editor** do Supabase e execute o conteúdo completo e mais recente de `supabase/schema.sql`. Isso também cria o bucket privado para anexos.
3. Em **Project Settings → API** (ou **API Keys**), copie a **Project URL** e a chave **publishable** (ou anon/public).
4. Abra o KatCord publicado. Na primeira tela, cole a URL e a chave publicável.
5. Em **Authentication → URL Configuration**, configure o endereço do KatCord como Site URL e Redirect URL.
6. Cadastre uma conta e confirme o e-mail, se a confirmação estiver habilitada.

**Segurança:** nunca coloque a chave `service_role` nem uma chave secreta no navegador. O app só deve receber a URL do projeto e a chave publicável.

## Como testar servidores
- Entre na sua conta e clique no botão **＋** da coluna esquerda para criar um servidor.
- O KatCord mostrará um código de convite. Compartilhe esse código com outra conta.
- A outra conta usa o botão **↗** para entrar pelo convite.
- Dentro de um servidor, use o **＋** ao lado de CANAIS para criar um canal de texto. O botão **⚙** permite ao dono alterar cargos.
- Em **Amigos**, informe o nome exato do usuário para enviar um pedido. A outra pessoa pode aceitar pelo mesmo botão; depois, uma nova conversa privada pode ser aberta.

## Instalação no celular e PC
Depois de publicar em HTTPS, abra o endereço no Chrome ou navegador compatível. Quando o navegador oferecer instalação, use **Instalar aplicativo**. O botão de instalação do KatCord aparece quando o navegador disponibiliza essa opção.

## O que ainda não está pronto
Esta versão ainda não é um clone completo do Discord. Chamadas de voz/vídeo, mensagens privadas funcionais, gestão completa de amizades, upload de arquivos/imagens, cargos e permissões configuráveis, moderação, bots, notificações push e aplicativo Android nativo ainda precisam ser implementados. O MCP interno também não foi criado nesta etapa.
