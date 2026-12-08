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
O GitHub Actions publica automaticamente os arquivos na branch `gh-pages`. Na primeira vez, abra **Settings → Pages** no repositório, escolha **Deploy from a branch**, selecione `gh-pages` e `/(root)`, e salve. Depois, abra:
https://enzoneymar68-ux.github.io/Katyy/

## Configurar o banco (necessário antes de criar conta)
O cadastro não funciona até conectar um projeto Supabase próprio. Faça isso uma única vez:

1. Acesse https://supabase.com/dashboard e crie uma conta Supabase ou entre na sua.
2. Toque em **New project**, escolha uma organização, dê o nome `KatCord`, crie uma senha forte para o banco e escolha uma região próxima. Guarde a senha do banco em local seguro.
3. Aguarde o projeto terminar de ser criado.
4. No menu do projeto, abra **SQL Editor → New query**.
5. No GitHub, abra `supabase/schema.sql`, copie o arquivo inteiro, cole no SQL Editor e toque em **Run**. Aguarde aparecer que a consulta foi executada.
6. No Supabase, abra **Project Settings → API** ou **Settings → API Keys**. Copie a **Project URL** e a chave **Publishable** (ou a chave antiga **anon public**).
7. Abra o KatCord no endereço acima. Na janela **Configurar o KatCord**, cole a URL no primeiro campo e a chave publicável no segundo; toque em **Conectar**.
8. Quando a tela do KatCord carregar, toque em **Entrar → Criar conta**, informe seu e-mail e uma senha com pelo menos 6 caracteres.
9. Se aparecer a mensagem para confirmar e-mail, abra a caixa de entrada e toque no link recebido. Depois volte ao KatCord e entre com o mesmo e-mail e senha.

**Se o link de confirmação não chegar:** no painel Supabase, abra **Authentication → Providers → Email**. Para um primeiro teste, você pode desativar temporariamente a confirmação de e-mail (Confirm email), salvar, e tentar criar a conta novamente. Reative a confirmação antes de abrir o cadastro ao público.

**Segurança:** use somente a Project URL e a chave Publishable/anon no navegador. Nunca cole a senha do banco, `service_role` ou qualquer chave secreta no KatCord.

## Como testar servidores
- Entre na sua conta e clique no botão **＋** da coluna esquerda para criar um servidor.
- O KatCord mostrará um código de convite. Compartilhe esse código com outra conta.
- A outra conta usa o botão **↗** para entrar pelo convite.
- Dentro de um servidor, use o **＋** ao lado de CANAIS para criar um canal de texto. O botão **⚙** permite ao dono alterar cargos.
- Em **Amigos**, informe o nome exato do usuário para enviar um pedido. A outra pessoa pode aceitar pelo mesmo botão; depois, uma nova conversa privada pode ser aberta.

## Instalação no celular e PC
Depois de publicar em HTTPS, abra o endereço no Chrome ou navegador compatível. Quando o navegador oferecer instalação, use **Instalar aplicativo**. O botão de instalação do KatCord aparece quando o navegador disponibiliza essa opção.

## O que ainda falta
Esta versão é uma base funcional em desenvolvimento, não um clone completo do Discord. Chamadas de voz/vídeo, bots, notificações push, moderação avançada, permissões detalhadas, aplicativo Android nativo e integrações MCP ainda não estão prontos. O backend só funciona depois que cada usuário configura o projeto Supabase e executa o SQL acima.
