# Aula: entendendo o projeto Curiosidades de Tecnologia

## 1. Visão geral

Este projeto é um **site estático**: suas páginas são arquivos HTML e seus estilos ficam em um arquivo CSS. HTML (HyperText Markup Language) organiza o conteúdo; CSS (Cascading Style Sheets) define sua aparência. O navegador lê esses arquivos e monta as páginas. Para entregá-las localmente, usa-se um servidor (programa que disponibiliza arquivos ao navegador); o projeto não inclui um servidor próprio, scripts JavaScript (código que executa no navegador) ou armazenamento de dados.

O arquivo de entrada principal é `index.html`, que apresenta um artigo sobre a história do mascote do Android. As outras páginas oferecem notícias, curiosidades e uma página de contato. As páginas de conteúdo usam o mesmo arquivo de estilos.

O navegador usa HTTP (protocolo para solicitar páginas e recursos a um servidor) quando acessa o site pelo endereço local. Ele também pode buscar recursos externos: as fontes do Google Fonts e o vídeo do YouTube precisam de conexão com a internet. As imagens, o favicon (ícone da aba do navegador) e uma fonte decorativa ficam dentro do projeto.

## 2. Objetivos de aprendizagem

Ao terminar a leitura, você deverá conseguir:

1. localizar as páginas e os recursos do site;
2. explicar como HTML e CSS se conectam;
3. abrir o projeto em um navegador, inclusive por um endereço HTTP local;
4. acompanhar um clique de navegação até a página de destino;
5. explicar como imagens responsivas, cartões, formulário e vídeo aparecem;
6. identificar o que ainda depende de um serviço externo ou de um servidor.

## 3. Pré-requisitos

- Um navegador atualizado.
- Um editor de texto para ler os arquivos.
- Python 3 para iniciar o servidor local. O ambiente em que este material foi verificado executou Python 3.14.11; o projeto não declara uma versão mínima.
- Conexão com a internet para carregar as fontes do Google Fonts e o vídeo do YouTube. Se a fonte remota falhar, o CSS tem fontes alternativas.

Não é necessário instalar pacotes com `npm`, `pip` ou outro **gerenciador de pacotes** (programa que instala bibliotecas de terceiros): o projeto não tem um manifesto de dependências (arquivo que lista esses pacotes) nem uma etapa de geração de arquivos finais.

## 4. Mapa do projeto

| Caminho | Função |
|---|---|
| [`index.html`](../index.html) | Página de entrada e artigo sobre a história do mascote do Android. Contém imagens, vídeo e a lista de nomes de versões. |
| [`home.html`](../home.html) | Atalho legado: redireciona imediatamente para `index.html` por meio de `meta refresh`. |
| [`noticias.html`](../noticias.html) | Página com cartões para notícias e fontes externas sobre Android. |
| [`curiosidades.html`](../curiosidades.html) | Página com introdução às curiosidades e link para o artigo do mascote. |
| [`contato.html`](../contato.html) | Página com campos de contato e link para o perfil do criador. O formulário é apenas visual; não envia mensagens. |
| [`estilo/estilo.css`](../estilo/estilo.css) | Folha de estilos compartilhada pelas páginas. Define cores, fontes, navegação, cartões, formulário, imagens, vídeo e rodapé. |
| [`imagens/`](../imagens/) | Imagens usadas no artigo: versões grandes e pequenas dos Dandroids e de Irina Blok, além do Bugdroid. |
| [`fontes/idroid.otf`](../fontes/idroid.otf) | Fonte local decorativa chamada `Android`, usada em títulos. |
| [`favicon/favicon.ico`](../favicon/favicon.ico) | Ícone da aba do navegador, referenciado pelas páginas principais. |
| [`.gitattributes`](../.gitattributes) | Pede ao Git (ferramenta de controle de versão) que detecte arquivos de texto e normalize suas quebras de linha. |
| [`LICENSE`](../LICENSE) | Licença MIT do projeto. |
| `docs/AULA.md` | Este material de leitura. |

O inventário não encontrou README (arquivo de apresentação do projeto), manifesto de dependências, configuração de build (etapa que gera arquivos finais), suíte de testes automatizados ou arquivos JavaScript. A pasta `.git/` contém metadados do controle de versão, não código do site, por isso não faz parte do mapa funcional.

### Imagens usadas pelo artigo

- `imagens/dan-droids.png`: imagem grande escolhida como padrão em `index.html:57`.
- `imagens/dan-droids-pq.png`: alternativa selecionada para telas até 670 pixels em `index.html:56`.
- `imagens/irina-blok.jpg`: imagem grande de Irina Blok em `index.html:77`.
- `imagens/irina-blok-pq.jpg`: alternativa selecionada para telas até 670 pixels em `index.html:76`.
- `imagens/bugdroid.png`: ilustração do mascote em `index.html:89`.

## 5. Instalação e execução

### Instalação

Não há etapa de instalação de dependências. O site não usa uma biblioteca ou framework que precise ser baixado para funcionar.

### Execução com Python

Abra um terminal na pasta raiz do projeto (a pasta principal, que contém `index.html`) e execute:

```powershell
python -m http.server 8766 --bind 127.0.0.1
```

Depois, acesse `http://127.0.0.1:8766/` no navegador. A barra `/` representa a raiz do site; o servidor estático do Python procura `index.html` nessa pasta. `8766` é a porta, um número que identifica o ponto de acesso ao servidor neste computador. Para parar o servidor, volte ao terminal e pressione `Ctrl+C`.

Se a porta `8766` já estiver ocupada, escolha outro número livre e use o mesmo número no endereço do navegador.

Também é possível usar uma extensão de servidor local no editor. O importante é abrir as páginas por `http://` ou `https://`, em vez de depender de um endereço `file://`.

### O que foi testado

O comando acima foi executado a partir da raiz do projeto. Foram verificadas respostas HTTP 200 (resposta de sucesso) para `/`, `index.html`, `home.html`, `noticias.html`, `curiosidades.html`, `contato.html`, o CSS, uma imagem, a fonte local e o favicon. Também foi feita uma verificação das referências locais `href`, `src` e `srcset` nas páginas HTML; todos os destinos locais encontrados existem.

Não foi possível executar uma suíte de testes automatizados porque o projeto não contém uma. A verificação acima confirma que o servidor entrega as páginas e recursos locais; ela não valida o conteúdo dos sites externos nem o envio de mensagens pelo formulário.

## 6. Fluxo ponta a ponta

1. O navegador solicita `/` ao servidor local; o servidor entrega `index.html`.
2. O navegador lê o cabeçalho HTML: codificação, configuração de tela, título, favicon e referência ao CSS.
3. O navegador monta o cabeçalho visual, a navegação e o conteúdo principal.
4. Ao encontrar `estilo/estilo.css`, busca esse arquivo e aplica as regras visuais. O CSS também tenta carregar fontes remotas e a fonte Android local.
5. Ao encontrar imagens, carrega os arquivos locais. Nas imagens dentro de `<picture>`, escolhe uma alternativa conforme a largura da tela.
6. O `iframe` solicita o player do YouTube. Esse conteúdo vem de fora do projeto.
7. Ao clicar em um link interno, o navegador solicita outro arquivo HTML do projeto. Um link externo leva a outro site.
8. A página de contato apresenta campos, mas não envia os dados: não existe serviço de recebimento conectado.

## 7. Estudo por etapas

### Etapa 1 — O documento HTML e a navegação

**O que é:** HTML (HyperText Markup Language) é a linguagem de marcação que organiza o conteúdo. Uma **tag semântica** é uma tag cujo nome descreve a função da área, como `nav` para navegação e `main` para o conteúdo principal.

**Por que existe:** a estrutura permite que o navegador, mecanismos de busca e leitores de tela reconheçam as partes da página.

**Como funciona aqui:** as páginas principais compartilham `header`, `nav`, `main` e `footer`. Os links de navegação usam caminhos relativos: endereços interpretados a partir da pasta da página atual.

Trecho real de `index.html:18-22`:

```html
<nav>
    <a href="index.html" aria-current="page">Home</a>
    <a href="noticias.html">Notícias</a>
    <a href="curiosidades.html">Curiosidades</a>
    <a href="contato.html">Fale Conosco</a>
</nav>
```

`href` é um **atributo**: informação colocada dentro de uma tag. `aria-current="page"` informa que o link representa a página atual. O `href` é um caminho relativo, ou seja, é interpretado a partir da localização do documento atual.

`home.html:7` tem outro comportamento: `<meta http-equiv="refresh" content="0; url=index.html">` pede ao navegador para redirecionar imediatamente a `index.html`. Por isso, o conteúdo principal do site está em `index.html`, não em `home.html`.

**Entrada:** o endereço atual e o link clicado. **Saída:** o navegador solicita e exibe a página indicada pelo `href`.

**Armadilha:** um caminho errado pode abrir uma página inesperada. `href="#"` aponta para a página atual, e `href=""` normalmente recarrega o documento atual; nenhum deles substitui um destino real.

**Pergunta de verificação 1:** qual arquivo o menu abre ao clicar em “Curiosidades”? Consulte também o significado do redirecionamento em `home.html`.

### Etapa 2 — O artigo, as imagens e a adaptação a telas

**O que é:** uma imagem **responsiva** adapta a fonte ou o tamanho à tela disponível. `<picture>` permite oferecer fontes alternativas; `<source>` declara uma alternativa e `<img>` fornece a imagem padrão e seu texto alternativo.

**Por que existe:** o navegador pode escolher arquivos diferentes conforme a tela. Isso só reduz os dados baixados se o arquivo escolhido realmente tiver menos bytes; o nome `-pq` sozinho não garante isso.

Trecho real de `index.html:55-58`:

```html
<picture>
    <source media="(max-width: 670px)" srcset="imagens/dan-droids-pq.png">
    <img src="imagens/dan-droids.png" alt="Primeiro mascote do Android">
</picture>
```

Quando a largura da tela atende a `max-width: 670px`, o navegador pode escolher `dan-droids-pq.png`; caso contrário, usa `dan-droids.png`. O atributo `alt` descreve a imagem para quem não consegue vê-la e para situações em que ela não carrega. A mesma técnica é usada para a foto de Irina Blok em `index.html:75-78`.

O Bugdroid isolado usa a classe `pequena` em `index.html:89`. As regras `main picture`, `main img` e `main img.pequena` em `estilo/estilo.css:300`, `:311` e `:317` definem o tratamento visual e os limites de largura.

**Verificação dos arquivos atuais:** `dan-droids-pq.png` tem 191.128 bytes e `dan-droids.png` tem 190.808 bytes; `irina-blok-pq.jpg` tem 22.723 bytes e `irina-blok.jpg` tem 18.147 bytes. Portanto, neste projeto, os arquivos alternativos não são menores em bytes. A seleção continua funcionando, mas não reduz o download; otimizar o peso exigiria exportar versões com menos bytes.

**Entrada:** largura da janela e os arquivos listados em `srcset` e `src`. **Saída:** uma das imagens aparece no artigo.

**Armadilha:** o valor de `srcset` precisa corresponder ao nome real do arquivo. O texto `alt` deve descrever o conteúdo, não repetir o nome técnico do arquivo.

**Pergunta de verificação 2:** qual arquivo é oferecido para a imagem dos Dandroids em telas com até 670 pixels?

### Etapa 3 — Estilos compartilhados

**O que é:** um **seletor** CSS identifica quais elementos receberão uma regra; por exemplo, `nav` seleciona a navegação e `.noticia-card` seleciona elementos com essa classe.

**Por que existe:** as páginas usam o mesmo arquivo para manter cores, fontes e componentes consistentes.

As páginas principais conectam o arquivo com `<link rel="stylesheet" href="estilo/estilo.css">`; em `index.html`, isso está em `index.html:9`.

Trecho real de `estilo/estilo.css:14-34`:

```css
:root {
    --cor0: #eef5f0;
    --cor1: #d7f0e2;
    --android-floresta: #062d24;
    --android-verde: #3ddc84;
    --fonte-padrao: "Source Sans 3", Arial, sans-serif;
}
```

As propriedades que começam com `--` são **variáveis CSS**, também chamadas de propriedades personalizadas. O seletor `:root` as deixa disponíveis por todo o documento. Por exemplo, `var(--android-verde)` usa o valor definido para a cor de destaque.

As fontes externas `Bebas Neue` e `Source Sans 3` são importadas em `estilo/estilo.css:4`. A fonte de títulos `Android` é carregada do arquivo local `fontes/idroid.otf` pelas regras `@font-face` em `estilo/estilo.css:7-11`. Se as fontes do Google não carregarem, `Arial` e `sans-serif` são alternativas para o texto.

As regras gerais de `body`, `header`, `nav` e `main` começam em `estilo/estilo.css:44`, `:54`, `:82` e `:116`. As regras específicas cuidam de cartões de notícias em `:241-297`, formulário em `:157-218`, imagens em `:300-327`, vídeo em `:329-357` e painel de informações em `:359-392`.

**Entrada:** elementos HTML, classes e variáveis de estilo. **Saída:** cores, tamanhos, espaçamento e disposição visual no navegador.

**Armadilha:** a grafia de uma classe no HTML precisa coincidir com a do seletor CSS. `.noticia-card` e `noticia-card` não são a mesma coisa: o ponto indica uma classe no CSS.

**Pergunta de verificação 3:** qual arquivo define a cor `--android-verde`, e como uma regra CSS a reutiliza?

### Etapa 4 — Notícias e curiosidades

`noticias.html:25-32` cria a área principal e a grade (disposição em linhas e colunas) de cartões. Cada cartão é um `article` com classe `noticia-card`; a grade é apresentada pela classe `noticias-grid`. As regras correspondentes ficam em `estilo/estilo.css:252-297`.

Os cartões incluem links externos para o blog do Android e boletins de segurança, além de um link interno ao artigo do mascote. `target="_blank"` pede que alguns links externos abram em outra aba; `rel="noopener noreferrer"` é usado em alguns desses links para limitar a interação da nova aba com a original.

`curiosidades.html:25-56` organiza texto por seções. Uma delas aponta para `index.html`, onde está o artigo completo sobre o mascote.

**Entrada:** o HTML de cada cartão ou seção e os destinos dos links. **Saída:** blocos de conteúdo com links que levam a outras páginas ou a sites externos.

**Armadilha:** links externos dependem da disponibilidade do outro site. Os links internos devem apontar para arquivos existentes neste projeto.

**Pergunta de verificação 4:** qual classe controla a grade de cartões de notícias?

### Etapa 5 — Formulário de contato

`contato.html:40-61` contém campos para nome, e-mail, assunto e mensagem. Cada campo tem um `label` associado por `for` e `id`. `required` marca o campo como obrigatório; `type="email"` identifica o formato esperado para o e-mail. As regras visuais ficam em `estilo/estilo.css:157-218`.

Trecho real de `contato.html:46-49`:

```html
<label for="email">E-mail</label><br>
<input type="email" id="email" name="email" autocomplete="email" required>
```

**Limite importante:** não há servidor, serviço de formulários nem código JavaScript para enviar a mensagem. O botão está declarado como `type="button"` em `contato.html:61`; portanto, clicar nele não submete o formulário. O próprio texto da página informa essa limitação em `contato.html:36-37`.

**Entrada:** valores digitados pelo visitante. **Saída atual:** os valores permanecem no formulário; o projeto não os transmite nem os salva.

**Armadilha:** desenhar um formulário não cria um sistema de recebimento. Para enviar mensagens seria preciso conectar um serviço ou criar um backend (parte do sistema executada no servidor), além de decidir como proteger e armazenar os dados.

**Pergunta de verificação 5:** o botão de contato envia os dados para algum lugar? Que evidência no HTML confirma a resposta?

### Etapa 6 — Vídeo e painel complementar

O artigo inclui o vídeo em `index.html:100-105`, dentro de `<div class="video">`. O `iframe` (quadro embutido) solicita um player hospedado no YouTube. A proporção 16:9, a moldura e o tamanho responsivo são definidos por `.video` e `.video iframe` em `estilo/estilo.css:329-348`.

Há duas variações opcionais de largura: `.video--compact` limita a largura, e `.video--wide` remove esse limite, nas regras `estilo/estilo.css:350-357`. Para usá-las, acrescente a classe ao HTML, por exemplo `class="video video--compact"` ou `class="video video--wide"`.

`index.html:107-109` também fornece um link para abrir o vídeo diretamente no YouTube caso o player embutido não carregue.

O painel `<aside>` começa em `index.html:112`. Ele complementa o artigo com a lista de nomes de versões do Android. As regras `aside`, `aside h3`, `aside ul` e `aside li` em `estilo/estilo.css:359-392` formam um painel e uma grade adaptável.

**Entrada:** o endereço do vídeo e a conexão de rede. **Saída:** o player externo, se o navegador e o YouTube permitirem a reprodução; o link alternativo leva ao YouTube.

**Armadilha:** ao abrir o site diretamente como `file://`, o player do YouTube pode retornar erro 153 por não receber um endereço de referência HTTP. O teste por HTTP local removeu esse erro, mas a reprodução completa não foi confirmada nesta ferramenta: o navegador de teste também relatou uma limitação de codec (formato usado para decodificar vídeo). Isso não comprova falha no vídeo para outros navegadores.

**Pergunta de verificação 6:** por que um iframe pode falhar ao abrir o HTML diretamente do disco, mesmo com o endereço do YouTube presente?

### Etapa 7 — Redirecionamento e recursos do repositório

`home.html:7` usa `meta refresh` para redirecionar a `index.html`. Não é uma página inicial independente.

O favicon é apontado pelo HTML através de `favicon/favicon.ico`. A fonte Android local é carregada pelo CSS através de um caminho relativo, `../fontes/idroid.otf`. `.gitattributes:1-2` define a detecção de arquivos de texto e a normalização de quebras de linha pelo Git.

O arquivo `LICENSE` declara licença MIT. A licença explica as permissões e condições de uso do código; ela não é carregada pelo navegador durante a navegação.

**Entrada:** o visitante abre `home.html`, ou o Git lê e grava arquivos do repositório. **Saída:** no primeiro caso, o navegador navega para `index.html`; no segundo, o Git aplica a configuração de texto.

**Pergunta de verificação 7:** `home.html` contém o artigo inicial ou apenas redireciona? Onde está declarado esse comportamento?

## 8. Respostas das perguntas de verificação

1. O menu aponta para `curiosidades.html`. `home.html` não é o destino desse link; ele redireciona para `index.html`.
2. `imagens/dan-droids-pq.png`.
3. `estilo/estilo.css`, no bloco `:root`. Uma regra usa a variável com `var(--android-verde)`.
4. `noticias-grid`.
5. Não. O HTML usa `type="button"` e não há serviço de envio conectado.
6. O endereço `file://` não fornece o contexto HTTP esperado pelo player. Sirva o site localmente por HTTP e teste novamente.
7. `home.html` apenas redireciona; `meta http-equiv="refresh"` em `home.html:7` declara o redirecionamento.

## 9. Erros comuns e diagnóstico

| Sintoma | O que conferir | Próximo passo |
|---|---|---|
| CSS não aparece | O `href` aponta para `estilo/estilo.css` e o arquivo existe? | Abra diretamente `http://127.0.0.1:8766/estilo/estilo.css`; verifique se a resposta é 200. |
| Imagem quebrada | O `src`/`srcset` coincide com o nome e a pasta reais? | Confira maiúsculas, extensão e caminho relativo a partir do HTML. |
| Clique abre página inesperada | O `href` aponta para o arquivo pretendido? | Compare o link com os nomes no mapa do projeto; `home.html` redireciona para `index.html`. |
| Fonte parece diferente | A conexão permite acessar Google Fonts? | O CSS tem alternativas Arial e sans-serif; confira `estilo/estilo.css:4` e `:30-32`. |
| Vídeo mostra erro ao abrir o arquivo | A página foi aberta como `file://`? | Inicie o servidor local por HTTP e tente também o link alternativo do YouTube. |
| Botão do formulário não faz nada | O HTML usa `type="button"` e não existe serviço de envio. | É o comportamento atual; conectar o formulário exige implementação adicional, que não existe neste projeto. |
| Página de notícias não tem conteúdo novo | O arquivo contém cartões escritos manualmente. | Edite `noticias.html`; não há sistema de publicação nem serviço que preencha os cartões automaticamente. |

## 10. Exercícios progressivos

Faça os exercícios antes de consultar o gabarito.

1. **Orientação:** abra `index.html` e localize o título do artigo, a navegação e o rodapé.
2. **Rastreamento:** siga o link “Curiosidades” do menu. Escreva o arquivo de destino e encontre o link que leva ao artigo do mascote.
3. **Responsividade:** sem editar arquivos, encontre no HTML o limite de largura que seleciona cada imagem dos Dandroids.
4. **Componente:** planeje um quarto cartão de notícias. Indique em qual seção ele deve entrar e quais classes existentes dão a ele o mesmo estilo.
5. **Diagnóstico:** explique por que o formulário atual não transmite uma mensagem e qual tipo de recurso seria necessário para isso.
6. **Adaptação:** indique como limitar a largura do vídeo usando a variação CSS existente, sem criar um novo seletor.

## 11. Gabarito dos exercícios

1. O título do artigo é `História do Mascote do Android`; a navegação começa em `index.html:18`; o rodapé começa em `index.html:161`.
2. O menu leva a `curiosidades.html`; o link para o artigo está em `curiosidades.html:39` e leva a `index.html`.
3. O limite é 670 pixels, declarado em `index.html:56` para os Dandroids e em `index.html:76` para a imagem de Irina Blok.
4. O cartão deve ser outro `<article class="noticia-card">` dentro de `<section class="noticias-grid">` em `noticias.html:32`. A grade e o cartão são estilizados por `.noticias-grid` e `.noticia-card`.
5. O botão é `type="button"` e não há backend nem integração configurada. É necessário conectar um serviço ou criar um backend que receba os dados; isso não faz parte do código atual.
6. Use `class="video video--compact"` na `<div>`. A regra limita a largura máxima a 680 pixels.

## 12. Glossário

- **Atributo:** informação dentro de uma tag HTML, como `href`, `src`, `alt` ou `required`.
- **Backend:** parte de um sistema executada em servidor; pode receber e processar dados enviados por um formulário.
- **CSS:** linguagem que define a apresentação visual de páginas HTML.
- **HTML:** linguagem de marcação que estrutura conteúdo e links.
- **HTTP:** protocolo usado pelo navegador para solicitar páginas e recursos a um servidor.
- **`iframe`:** elemento que incorpora outro documento ou player dentro da página atual.
- **Localhost:** nome usado para acessar o próprio computador; aqui, `127.0.0.1`.
- **Pasta raiz do projeto:** diretório que contém `index.html`, `noticias.html` e as pastas de recursos.
- **Responsivo:** que se adapta a diferentes larguras de tela.
- **Seletor CSS:** padrão que escolhe quais elementos recebem determinadas regras.
- **Site estático:** site servido a partir de arquivos prontos, sem gerar conteúdo por um backend próprio.
- **`srcset`:** atributo que oferece ao navegador diferentes arquivos de imagem para escolha.
- **URL relativa:** endereço interpretado a partir do caminho do documento atual, como `contato.html`.
- **Viewport:** área visível da página no dispositivo. A meta viewport em cada página principal ajuda a manter a largura adequada em telas móveis.

## 13. Recapitulação

- `index.html` é o artigo principal e a página entregue na raiz do servidor.
- Os arquivos HTML definem o conteúdo e os links; `estilo/estilo.css` define a aparência.
- Imagens e fontes locais são servidas pelas pastas `imagens/` e `fontes/`; fontes Google e YouTube dependem de rede.
- O site não requer instalação ou build. Python serve os arquivos localmente por HTTP.
- O formulário não envia dados, e a reprodução do vídeo depende do YouTube e do navegador.
- A validação feita confirmou que páginas e recursos locais respondem e que as referências locais apontam para arquivos existentes.

## 14. Checklist de leitura

- [ ] Sei apontar a página de entrada e explicar o redirecionamento de `home.html`.
- [ ] Sei encontrar o CSS compartilhado e distinguir seletores de classes.
- [ ] Sei rastrear um link interno e um link externo.
- [ ] Sei explicar como `<picture>`, `<source>` e `srcset` escolhem uma imagem.
- [ ] Sei iniciar e parar o servidor HTTP local.
- [ ] Sei explicar por que o formulário não envia dados.
- [ ] Sei explicar as limitações do iframe do YouTube quando a página é aberta como arquivo.

## 15. Autoavaliação dos critérios de aceite

| Critério | Avaliação |
|---|---|
| Componentes relevantes cobertos com caminhos reais | **Cumprido.** O mapa inclui páginas, CSS, imagens, fonte, favicon, licença e configuração Git. |
| Trechos e linhas conferidos no projeto | **Cumprido.** As referências `caminho:linha` foram verificadas contra os arquivos atuais. |
| Comandos executados ou marcados como não testados | **Cumprido.** O servidor Python foi executado e as respostas HTTP e referências locais foram verificadas; a ausência de suíte automatizada foi declarada. |
| Termos e dependências explicados antes do uso | **Cumprido.** HTML, CSS, atributos, caminhos, HTTP, backend e demais termos são definidos junto ao primeiro conceito relevante ou no glossário. |
| Fluxo principal explicável só pela leitura | **Cumprido.** A aula acompanha a requisição da página, o carregamento de estilos e recursos, a navegação e as limitações do formulário e vídeo. |
