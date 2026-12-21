# Play CRM: Gestão Consultiva de Viagens

CRM da Pause Viagens. Site estático (React + Tailwind), sem servidor e sem banco de dados: os dados ficam no navegador de quem usa.

## Estrutura de pastas

```
(raiz do repositório)
  package.json            lista das dependências e dos comandos
  tailwind.config.js      configuração do Tailwind (versão 3.4.17)
  wrangler.jsonc          configuração para publicar como Worker na Cloudflare (aponta para dist)
  .gitignore              o que NÃO vai para o GitHub
  .node-version           versão do Node usada na Cloudflare (20)
  README.md               este guia
  docs/ANALISE.md         análise do projeto (tecnologia, dados, dependências)
  src/
    app.jsx               o CRM inteiro (código original, sem alterações)
    index.html            página base
    styles.css            estilos (Tailwind + estilos próprios do CRM)
  public/
    favicon.svg           ícone da aba
    _headers              cabeçalhos de segurança da Cloudflare
  scripts/
    build.mjs             gera a pasta dist (o site pronto)
    serve.mjs             servidor local para testar
    check.mjs             confere se o projeto está completo
```
A pasta `dist/` e a `node_modules/` são geradas automaticamente: **não** vão para o GitHub.

## Testar no seu computador (opcional)
Precisa do Node.js 18 ou mais novo (nodejs.org, versão LTS).
```
npm install
npm run build
npm start
```
Abra http://localhost:8080. Para conferir se está tudo no lugar: `npm run check`.

## Passo a passo: GitHub (usando só o site, sem instalar nada)
1. Crie sua conta em github.com (grátis).
2. Clique em **New repository**. Nome: `play-crm`. Marque **Private** (privado). Não marque nenhuma opção de README ou .gitignore. Clique em **Create repository**.
3. No seu computador, descompacte o .zip (clique com o botão direito > Extrair tudo). Os arquivos já saem soltos: você deve ver `package.json`, `src`, `scripts`... direto na pasta extraída, sem pasta `play-crm` dentro.
4. No repositório vazio, clique em **uploading an existing file**.
5. Abra a pasta onde você extraiu o .zip, selecione **todo o conteúdo** (todos os arquivos e pastas, inclusive os que começam com ponto, como `.gitignore` e `.node-version`) e arraste para a janela do GitHub. Importante: o `package.json` precisa ficar na primeira tela do repositório, não dentro de outra pasta.
6. Aguarde terminar o envio e clique em **Commit changes**.
7. Confira no GitHub: na primeira tela do repositório devem aparecer `src`, `scripts`, `public`, `docs`, `package.json`, `README.md`, `tailwind.config.js`, `wrangler.jsonc`, `.gitignore` e `.node-version`.
   Se algum arquivo que começa com ponto não aparecer, use **Add file > Upload files** de novo só para eles (alguns computadores escondem esses arquivos; no Mac use Cmd+Shift+. para mostrá-los).

## Passo a passo: Cloudflare
A Cloudflare tem dois caminhos para publicar um site. Use o **A** (Pages). Se o painel só mostrar o **B** (Workers), ele também está pronto.

**Valores que valem nos dois caminhos:** build command `npm run build` | pasta de saída `dist` | variáveis de ambiente: nenhuma | Framework: None | Root directory: vazio.

### A) Cloudflare Pages
1. Crie sua conta em cloudflare.com (grátis).
2. No painel, vá em **Workers & Pages > Create > Pages > Connect to Git**.
3. Autorize a Cloudflare a acessar o GitHub e escolha o repositório `play-crm` (pode liberar só ele).
4. Preencha: Framework preset **None**; Build command `npm run build`; Build output directory `dist`; Root directory vazio.
5. Clique em **Save and Deploy**. Em cerca de 1 a 2 minutos o site abre em `https://play-crm.pages.dev` (ou parecido).
6. Cada alteração enviada ao GitHub é publicada de novo sozinha.

### B) Cloudflare Workers (se o painel levar você para "Create a Worker")
1. **Workers & Pages > Create > Import a repository** e escolha `play-crm`.
2. Project name: `play-crm`. Build command: `npm run build`. Deploy command: `npx wrangler deploy`. Root directory vazio.
3. O arquivo `wrangler.jsonc` do projeto já diz à Cloudflare para publicar a pasta `dist`. Sem ele, o site fica "página não existe".
4. Clique em **Deploy**. O endereço termina em `.workers.dev`.

### Se aparecer "página não existe" ou erro
- Abra o projeto na Cloudflare, aba **Deployments** (ou **Builds**), e veja o último item. Se estiver vermelho, abra o log: o erro aparece nas últimas linhas.
- Confira no GitHub se `package.json` aparece na primeira tela do repositório.
- Confira se o build command é `npm run build` e a saída é `dist`.

### Proteger o acesso (recomendado)
O site não tem login: quem tiver o endereço abre o CRM, mas vê apenas os dados do próprio navegador (vazio). Para travar o endereço, use **Cloudflare Zero Trust > Access > Applications** (grátis até 50 usuários) e permita só o seu e-mail.

## Levar seus dados do Claude para o site novo
Os dados não migram sozinhos, porque ficam ligados ao endereço onde você usa o CRM.
1. No CRM de antes (dentro do Claude): **Configurações > Exportar backup**. Guarde o arquivo .json.
2. No site novo: **Configurações > Restaurar** (escolha o arquivo). O sistema mostra o que será restaurado e pede confirmação.
3. Repita o passo 1 e 2 sempre que quiser levar dados de um aparelho para outro.

## Backup
Fora do Claude não existe a cópia automática diária. Use **Configurações > Exportar backup** com frequência (sugestão: toda sexta-feira) e guarde o arquivo em local seguro.

## O que não enviar ao GitHub
`node_modules/`, `dist/`, arquivos `.env`, arquivos de backup (`backup-play-crm-*.json`, pois têm dados de clientes) e qualquer senha ou chave. O `.gitignore` já cobre isso (inclusive os arquivos de backup), mas mesmo assim guarde os backups fora da pasta do projeto.

## Como atualizar o CRM no futuro
Peça a alteração ao Claude. Ele devolve o `src/app.jsx` novo. Substitua esse arquivo no GitHub (**Add file > Upload files**, mesmo nome) e a Cloudflare publica a nova versão.
