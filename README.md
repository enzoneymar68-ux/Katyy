# KatCord

Aplicativo de comunidade inspirado em apps de chat, com interface responsiva para celular e PC.

## O que esta primeira base já faz
- Interface escura adaptável a celular e computador.
- Cadastro e login por e-mail via Supabase Auth.
- Chat compartilhado em tempo real quando o backend estiver configurado.
- Três canais iniciais: geral, apresentações e ajuda.
- Histórico recente de mensagens carregado do banco.
- Segurança no banco com RLS: somente usuários autenticados podem ler e enviar mensagens.

## Publicar a interface
O projeto é estático. Para publicar gratuitamente pelo GitHub Pages:
1. Abra Settings → Pages no repositório.
2. Em Build and deployment, selecione Deploy from a branch.
3. Escolha a branch `main` e a pasta `/(root)`, depois salve.

## Configurar o backend gratuito (necessário para contas e chat)
1. Crie um projeto em https://supabase.com/.
2. No painel, abra SQL Editor, crie uma consulta e execute todo o conteúdo de `supabase/schema.sql`.
3. Em Project Settings → API (ou API Keys), copie a Project URL e a chave publicável (anon/public).
4. Abra o KatCord publicado. Na tela de configuração, cole a URL e a chave publicável.
5. Em Authentication → URL Configuration, adicione o endereço publicado do KatCord em Site URL e Redirect URLs.
6. Se o cadastro exigir confirmação, confirme o e-mail antes de entrar.

**Nunca use a chave `service_role` ou uma chave secreta no navegador.** A URL e a chave publicável ficam guardadas no armazenamento local do navegador usado para configurar o app.

## Limites desta versão
Esta é a fundação inicial do produto, não um clone completo do Discord. Ainda não existem chamadas de voz/vídeo, mensagens privadas, amigos funcionais, servidores/canais personalizados, anexos, bots, notificações push nem aplicativo Android nativo. Esses módulos precisam ser desenvolvidos em etapas próprias.
