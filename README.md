# NOIR MUSIC

Aplicativo web estático com visual próprio e integração Spotify via Authorization Code com PKCE.

## Antes de publicar
1. Crie um projeto no Spotify Developer Dashboard.
2. Copie o Client ID.
3. Publique este projeto na Vercel.
4. Depois de publicar, copie o endereço real do site, por exemplo `https://seu-projeto.vercel.app/`.
5. No Spotify Developer Dashboard, em Settings > Redirect URIs, adicione exatamente esse endereço, incluindo a barra final se aparecer na URL.
6. Abra o site publicado, cole o Client ID na configuração e clique em Conectar Spotify.

Importante: o Redirect URI precisa ser exatamente igual ao `window.location.origin + window.location.pathname` exibido no site. Se usar um domínio próprio, cadastre também o endereço exato do domínio publicado.

## Publicar pela Vercel
A forma mais simples é enviar estes arquivos para um repositório GitHub e depois, na Vercel, escolher Add New > Project e importar esse repositório. Não é necessário configurar um comando de build: é um site estático.

## Limitações
- O NOIR usa a Web API do Spotify para buscar músicas, artistas e álbuns.
- Os botões abrem a reprodução no Spotify; este projeto não extrai nem hospeda áudio comercial.
- Pré-visualizações e reprodução incorporada dependem dos recursos e permissões disponíveis no Spotify.
- Não coloque Client Secret, senha ou tokens permanentes no código.
- O Spotify pode restringir aplicativos em modo de desenvolvimento a usuários de teste autorizados.
