# PMAC STUDY — Central de Estudos

App estático e instalável para organizar sua preparação para o concurso da PMAC. Não precisa de servidor de aplicação, banco remoto ou dependências pagas.

## Rodar localmente

~~~powershell
python -m http.server 8000
~~~

Acesse http://localhost:8000. O servidor local permite testar o manifesto e o modo offline, que não funcionam ao abrir o HTML como arquivo local.

## Publicar de graça no GitHub Pages

1. Crie um repositório **público** no GitHub (GitHub Free oferece Pages para repositórios públicos).
2. Envie estes arquivos para a branch `main`.
3. Em **Settings → Pages**, escolha **GitHub Actions** como fonte.
4. O workflow em `.github/workflows/pages.yml` publica o app a cada atualização na branch principal.
5. Compartilhe o endereço Pages mostrado em **Settings → Pages**. Amigos podem instalar pelo menu do navegador no celular.

## Dados e privacidade

Cada navegador guarda matérias, notas e sessões localmente. O repositório não recebe os estudos dos usuários e não há login nem sincronização entre aparelhos. Exporte um backup antes de limpar os dados do navegador. Anexos ficam no IndexedDB; o backup JSON atual não inclui esses arquivos.

## Arquivos

- `index.html`: estrutura
- `styles.css`: interface responsiva
- `app.js`: funcionalidades
- `manifest.webmanifest` e `sw.js`: instalação e cache offline
