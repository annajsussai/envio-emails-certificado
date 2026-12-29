<div align="center">
  <h1>Envio de Certificados</h1>
  <p><strong>Automação do envio de certificados em massa por meio da conta do Gmail do usuário</strong></p>
</div>

<div align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E" alt="JavaScript">
  <img src="https://img.shields.io/badge/100%25-Client--side-blueviolet" alt="Client-side">
  <img src="https://img.shields.io/badge/Ano-2026-006400" alt="Ano 2026">
</div>

<div align="center">
  <p><a href="https://annajsussai.github.io/envio-emails-certificado/"><strong>🔗 Acesse o projeto</strong></a></p>
</div>

Ferramenta web destinada a **automatizar o envio em massa de certificados personalizados**. O usuário seleciona uma planilha com nomes e e-mails, indica os arquivos PDF (gerados por qualquer ferramenta de certificados), confere o pareamento entre nome e arquivo e envia os e-mails diretamente de sua própria conta do Gmail, sem transferir arquivos para um servidor intermediário.

<div align="center">
  <img src="./preview/homepage.png" alt="Tela da ferramenta de envio de certificados" width="100%">
</div>

<p align="center"><em>Fluxo guiado em cinco passos: conexão com o Google, carregamento da planilha e dos PDFs, redação da mensagem e conferência antes do envio.</em></p>

### Motivação

A ferramenta foi criada para atender a uma necessidade concreta: o envio dos certificados de participação da **2ª Oficina Juventudes na Gestão Costeira e Marinha**, realizada no âmbito da **Ação 8 do Plano de Ação Federal da Zona Costeira (PAF-ZC) 2025-2027**. A iniciativa é do **Ministério do Meio Ambiente e Mudança do Clima (MMA)**, em parceria com o **Projeto TerraMar (GIZ)**, com apoio da **Iniciativa Internacional do Clima (IKI)** e coordenação do **IA-RBMA** (Instituto Amigos da Reserva da Biosfera da Mata Atlântica), e tem como foco ampliar o engajamento de jovens na gestão costeira e marinha.

A participação da autora nessa iniciativa incluiu:

- Mobilização e articulação de coletivos de juventudes do Sudeste/SP, com mapeamento por formulário online e planilha compartilhada de contatos.
- Apoio à Oficina Participativa de validação da Estratégia de Implementação (convites e logística).
- Relatoria da 2ª Oficina Juventudes na Gestão Costeira e Marinha, certificada pelo MMA, GIZ TerraMar e IA-RBMA.
- Elaboração de relatórios mensais com a sistematização das atividades.

Como o envio manual de dezenas de certificados personalizados é repetitivo e sujeito a erros, a ferramenta foi desenvolvida para **uso geral**. Dessa forma, organizadores de eventos, cursos, oficinas ou workshops podem reaproveitá-la, bastando substituir a planilha e os PDFs.

## 📃 Funcionamento

<div align="center">
  <table>
    <thead>
      <tr><th width="10%">Passo</th><th width="30%">Etapa</th><th width="60%">Descrição</th></tr>
    </thead>
    <tbody>
      <tr><td>1</td><td><strong>Conexão com o Google</strong></td><td>Autenticação via OAuth com um Client ID próprio, gerado uma única vez no Google Cloud Console.</td></tr>
      <tr><td>2</td><td><strong>Planilha</strong></td><td>Envio de um arquivo <code>.xlsx</code> ou <code>.csv</code> com o nome e o e-mail de cada participante.</td></tr>
      <tr><td>3</td><td><strong>PDFs</strong></td><td>Seleção dos certificados (arquivos individuais ou pasta inteira), com pareamento automático aos nomes.</td></tr>
      <tr><td>4</td><td><strong>Mensagem</strong></td><td>Redação do assunto e do corpo do e-mail, com o marcador <code>{nome}</code> para personalização.</td></tr>
      <tr><td>5</td><td><strong>Conferência e envio</strong></td><td>Revisão da tabela de pareamento (nome, e-mail, PDF e situação), envio de teste ao próprio usuário e disparo em lote.</td></tr>
    </tbody>
  </table>
</div>

### Pareamento de arquivos

O nome de cada PDF é comparado ao nome registrado na planilha, desconsiderando acentos, diferenças entre maiúsculas e minúsculas e prefixos comuns de geradores de certificados (como `certificate_01_`). Quando há correspondência exata, a linha é marcada como **Pronto**. Quando a correspondência é aproximada, a linha é marcada como **Pronto · conferir**, para revisão manual antes do envio. Caso um PDF não seja localizado automaticamente, o usuário pode selecionar o arquivo correto na respectiva linha.

### Proteções no envio

- Confirmação antes do disparo, com aviso quando o volume se aproxima do limite diário do Gmail (geralmente 500 e-mails, podendo ser menor em contas novas).
- Histórico de envios salvo no navegador, que impede o reenvio a quem já recebeu o certificado, mesmo após o recarregamento da página.
- Botão para interromper o envio em lote a qualquer momento.
- Botão de teste, que envia um certificado de exemplo apenas ao próprio usuário, sem marcar nenhum participante como "enviado".


## Segurança e Privacidade

Este foi um aspecto central do projeto, uma vez que a ferramenta lida com nomes, e-mails e documentos pessoais.

### Processamento local, sem servidor próprio

A principal decisão de arquitetura da ferramenta é a **ausência de backend**. Trata-se de um único arquivo HTML, com CSS e JavaScript, hospedado como página estática no GitHub Pages, o que reduz significativamente os riscos de exposição de dados:

- **A planilha não é enviada a servidores.** O arquivo `.xlsx`/`.csv` é lido pela biblioteca SheetJS inteiramente em memória, no próprio navegador (via `FileReader`/`ArrayBuffer`).
- **Os PDFs não passam por intermediários.** Cada certificado é lido do disco como `ArrayBuffer`, convertido para base64 e anexado diretamente à requisição enviada à API do Gmail.
- **O e-mail segue do navegador diretamente para o Gmail.** A chamada `fetch` é feita para `https://gmail.googleapis.com` com o token do próprio usuário, sem etapa intermediária em que a autora ou terceiros possam acessar o conteúdo.
- **Não há banco de dados nem registros externos.** O registro dos envios permanece no navegador do remetente. Isso favorece a privacidade, mas implica que o histórico não é compartilhado entre computadores.
- **O código é auditável.** Por ser composta apenas de HTML, CSS e JavaScript, a página pode ter seu funcionamento verificado por qualquer pessoa no código-fonte antes do uso.

### Autenticação e permissões

- **Envio pela conta do próprio usuário**, mediante autenticação OAuth 2.0 (Google Identity Services). A ferramenta não acessa nem armazena a senha da conta.
- **Escopo mínimo de permissão:** o token solicitado é restrito a `gmail.send`, que permite apenas o envio de e-mails, sem acesso à caixa de entrada, aos contatos ou a outros dados do Google.
- **Token temporário:** permanece apenas em memória (variável JavaScript), expira automaticamente e é renovado a cada sessão. Nenhuma credencial de longa duração é armazenada.
- **Client ID público por natureza:** o Client ID do OAuth é um identificador, e não um segredo, razão pela qual pode constar no código. A proteção está nas "origens JavaScript autorizadas", configuradas no Google Cloud Console, que impedem outros sites de utilizar o mesmo Client ID para solicitar tokens.

### Dados armazenados localmente

Apenas três informações são mantidas no `localStorage` do navegador do usuário:

1. O Client ID informado, para evitar novo preenchimento.
2. As preferências de assunto e corpo do e-mail.
3. O histórico de destinatários que já receberam o certificado, para evitar envios duplicados.

Consequentemente, **esses dados ficam restritos ao navegador e ao computador utilizados**, de modo que o histórico não é transferido para outra máquina e **é apagado caso os dados do navegador sejam limpos**.

> ⚠️ **Importante:** por se tratar de uma ferramenta genérica, **cada usuário deve criar seu próprio Client ID** no Google Cloud Console e autorizar nele apenas o domínio em que a página será hospedada. Isso mantém o controle do Client ID com o responsável pelo respectivo projeto no Google Cloud.


## 🛠️ Tecnologias Utilizadas

<div align="center">
  <table>
    <thead>
      <tr><th width="30%">Categoria</th><th width="70%">Tecnologias</th></tr>
    </thead>
    <tbody>
      <tr><td><strong>Frontend</strong></td><td><code>HTML5</code>, <code>CSS3</code>, <code>JavaScript Vanilla</code></td></tr>
      <tr><td><strong>Leitura de planilhas</strong></td><td><code>SheetJS (xlsx.full.min.js)</code>, com suporte a <code>.xlsx</code>, <code>.xls</code> e <code>.csv</code></td></tr>
      <tr><td><strong>Autenticação</strong></td><td><code>Google Identity Services</code> (OAuth 2.0, escopo <code>gmail.send</code>)</td></tr>
      <tr><td><strong>Envio de e-mail</strong></td><td><code>Gmail API</code> (mensagens MIME multipart, anexo em base64)</td></tr>
      <tr><td><strong>Persistência</strong></td><td><code>localStorage</code> (configurações e histórico de envios)</td></tr>
    </tbody>
  </table>
</div>


## 🎨 Design e Experiência do Usuário

- Fluxo guiado em cinco passos numerados, da autenticação ao envio.
- Tabela de conferência antes do disparo, com indicação visual de situação (Pronto, Pronto · conferir e Erro).
- Barra de progresso durante o envio em lote.
- Interrupção segura do envio, sem perda do registro do que já foi enviado.
- Interface responsiva, com foco visível em todos os campos interativos.

---

<p align="center"><em>Ferramenta de uso geral, criada originalmente para o envio dos certificados da 2ª Oficina Juventudes na Gestão Costeira e Marinha (MMA / GIZ TerraMar / IKI / IA-RBMA), e reutilizável para qualquer evento, curso ou workshop.</em></p>
