# Seed SiteSucker para Vercel

Este projeto e uma pagina estatica com links para o SiteSucker seguir.

## Como subir na Vercel

1. Entre em https://vercel.com/new
2. Importe esta pasta como projeto ou arraste a pasta `vercel-sitesucker-seed` para a Vercel.
3. Framework: `Other`
4. Build Command: deixe vazio
5. Output Directory: deixe vazio
6. Deploy.

Depois use a URL da Vercel como URL inicial no SiteSucker.

## Configuracao no SiteSucker

Em `URL > Opcoes`:

```text
Restricao de URL: Ajustes de URL
```

Em `URL > Incluir`:

```text
https://realizadiplomas.com/
```

Em `URL > Excluir`:

```text
https://realizadiplomas.com/wp-admin/
https://realizadiplomas.com/wp-login.php
https://realizadiplomas.com/wp-comments-post.php
https://realizadiplomas.com/xmlrpc.php
```

