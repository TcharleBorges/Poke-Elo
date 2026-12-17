# Poké-Elo no GitHub Pages

1. Crie um repositório vazio no GitHub. No plano gratuito, use um repositório público para disponibilizar o endereço aos seus amigos.
2. Extraia o ZIP e envie o conteúdo extraído para a raiz do repositório, incluindo a pasta oculta `.github`. O workflow fica em `.github/workflows/publish.yml`.
3. Em **Settings → Pages → Source**, escolha **GitHub Actions**.
4. Em **Actions**, abra **Publicar Poké-Elo no GitHub Pages** e clique em **Run workflow** na branch principal. Quando terminar, abra o endereço exibido pelo job **deploy** e compartilhe-o.

O workflow remonta os arquivos do jogo e confere os hashes antes de publicar. Mantenha todos os arquivos em `chunks/`. O site publicado contém o export Web, com os nomes originais de HTML, JavaScript, PCK e WebAssembly.

No iPhone, abra o endereço no Safari. Use a orientação horizontal para aproveitar a tela. Se o áudio estiver bloqueado na abertura, toque no jogo para ativá-lo.
