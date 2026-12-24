# fsnovais-site

Landing page da FSNovais Web em HTML e CSS estáticos, sem JavaScript e sem etapa de build.

## Rodar localmente

```sh
docker build -t fsnovais-site .
docker run --rm -p 8080:8080 fsnovais-site
```

Abra <http://localhost:8080>. Sem Docker: `python3 -m http.server 8080 -d public`.

## Publicar

A stack roda em Docker Swarm e usa uma imagem gerada na própria VPS, com a mesma versão da tag do Git.

1. Com a versão na `main`, crie a tag: `git tag -a v1.0.0 -m "v1.0.0"` e `git push origin v1.0.0`.
2. Na VPS, gere a imagem a partir da tag:

   ```sh
   docker build -t fsnovais-site:v1.0.0 "https://github.com/FsnRorschach/fsnovais-site.git#v1.0.0"
   ```

3. No Portainer, crie ou atualize a stack com `APP_DOMAIN` e `APP_VERSION` (veja `.env.example`).

Para voltar uma versão, mude `APP_VERSION` para a anterior e atualize a stack.

Na primeira publicação, aponte antes o DNS de `fsnovais.com.br` na Cloudflare para a VPS e confirme que `contato@fsnovais.com.br` recebe mensagens. O `www` não é atendido por esta stack.

## Decisões

- **Fonte no próprio site:** a DM Sans (licença OFL, em `public/fonts`) não depende do Google Fonts. Ao trocar o arquivo, mude também o nome, porque o cache dele é de um ano.
- **CSP sem scripts:** recursos da Cloudflare que injetam JavaScript (Web Analytics, Rocket Loader) não funcionam sem ajustar o `nginx.conf`. Os comentários `email_off` no HTML evitam que ela reescreva os links de e-mail.

## Git

Branch de feature a partir de `dev` e PR para `dev`. `main`, `stage` e `dev` nunca são apagadas.
