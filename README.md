# Treinos

Contador de treinos com meta (padrão: 200 no ano). Um toque por dia de treino,
com ritmo necessário por semana, projeção, semana atual, últimos registros e
backup exportável. Os registros ficam salvos só no aparelho (localStorage) —
nada vai para o repositório.

## Publicar no GitHub Pages

1. Crie um repositório público chamado `treinos` no GitHub.
2. Envie estes arquivos para a raiz do repositório: `index.html`,
   `manifest.webmanifest`, `sw.js` e `icon.svg`
   (no site: **Add file → Upload files**).
3. No repositório, abra **Settings → Pages** e em **Build and deployment**
   escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`. Salve.
4. Em um ou dois minutos o app fica em
   `https://SEU-USUARIO.github.io/treinos/`.
5. No iPhone, abra esse endereço no Safari, toque em **Compartilhar →
   Adicionar à Tela de Início**. Ele abre como app e funciona offline.

## Backup

Em **Editar meta → Backup**, exporte o arquivo `.json` de vez em quando.
Se trocar de celular ou de endereço, importe o arquivo no app novo —
os registros não acompanham a troca de endereço sozinhos.
