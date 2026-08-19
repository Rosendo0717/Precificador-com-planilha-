# Precificador de Odds

Precificador estatístico de odds esportivas — app pessoal, single-file (HTML/CSS/JS),
funciona 100% offline depois de instalado. Sem OCR, sem chamada de API própria, sem
servidor: os dados dos jogos são digitados ou importados de uma planilha, e todo o
cálculo roda no navegador.

## Como colocar no ar (GitHub Pages)

1. Suba estes arquivos para este repositório (se você já está vendo isso no GitHub,
   já estão aqui — pule pro passo 2).
2. Vá em **Settings → Pages** (barra lateral esquerda).
3. Em **Source**, selecione **Deploy from a branch**.
4. Em **Branch**, selecione `main` (ou `master`) e a pasta `/ (root)`. Salve.
5. Espere um ou dois minutos. O GitHub mostra o link no topo da própria página de
   Settings → Pages, algo como:
   ```
   https://seuusuario.github.io/nome-do-repositorio/
   ```

## Instalar no iPhone

1. Abra o link acima no **Safari** do iPhone (precisa ser o Safari — "Adicionar à
   Tela de Início" não aparece em outros navegadores no iOS).
2. Toque no ícone de compartilhar (quadrado com seta pra cima) na barra de baixo.
3. Toque em **"Adicionar à Tela de Início"** e confirme.

Fica um ícone na tela de início, abre em tela cheia (sem barra do navegador), e
funciona sem internet depois da primeira vez que abrir.

## Atualizando depois de uma mudança

Sempre que este `index.html` for atualizado neste repositório, é só dar `git pull`
(ou subir os arquivos novos direto pelo site do GitHub) — o GitHub Pages publica a
versão nova automaticamente. Na próxima vez que você abrir o app no iPhone com
internet, ele baixa a atualização sozinho (o `service-worker.js` cuida disso; se
precisar forçar, feche o app pela lista de apps recentes e abra de novo).

## Estrutura do projeto

```
.
├── index.html          ← o app inteiro (motor de cálculo + interface)
├── manifest.json        ← metadados do PWA (nome, ícone, cor)
├── service-worker.js    ← cache offline
└── icons/                ← ícones do app em vários tamanhos
```

## Privacidade

Este link do GitHub Pages é público — qualquer pessoa com a URL consegue abrir o
app. Isso não expõe dado nenhum seu: o código-fonte não tem nenhuma informação
pessoal embutida, e os dados que você cadastra (jogos, histórico, calibração)
ficam salvos só no seu navegador/aparelho (`localStorage`), nunca são enviados
para lugar nenhum. Se quiser um link privado mesmo assim, crie o repositório como
**privado** — o GitHub Pages de repositório privado exige GitHub Pro/Team/Enterprise
para ficar acessível publicamente; no plano gratuito, Pages só funciona em
repositório público.
