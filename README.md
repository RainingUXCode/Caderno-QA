# Caderno de QA

O **Caderno de QA** é uma aplicação web para apoiar testes manuais de qualidade. Ele reúne checklists, anotações, histórico de sessões e relatórios em um só lugar, ajudando o testador a organizar o que verificou, o que encontrou e o que ainda precisa testar.

O caderno pode ser usado em projetos de diferentes tipos. Ele não executa testes automaticamente: serve para estruturar e registrar o trabalho de teste realizado pela pessoa.

## Como funciona

1. Em **Configurar projeto**, informe o nome do projeto, o nome padrão do testador e escolha um perfil: **Jogos, Web, Mobile, API, Desktop** ou **Personalizado**.
2. Na aba **Checklist**, marque os itens conforme testa. Cada perfil tem suas próprias categorias e progresso; trocar de perfil mantém os registros dos demais.
3. Em **Anotações**, registre bugs, observações, ideias e dúvidas, incluindo contexto e evidências quando necessário. Cada anotação fica associada ao perfil ativo e ao dia de teste aberto.
4. Em **Relatórios**, consulte a prévia, copie o texto ou exporte um documento Word. O relatório parcial usa os dados da sessão aberta; o semanal reúne as sessões do período escolhido. Ambos incluem apenas os registros e avaliações do perfil ativo.
5. Em **Histórico diário**, abra outro dia para consultar ou continuar uma sessão. A seção **Backup dos registros** permite exportar os dados em JSON ou restaurar um backup.

## Primeiros passos

### Usar pelo GitHub Pages

Acesse o [Caderno de QA](https://raininguxcode.github.io/Caderno-QA/) em um navegador atual. Na primeira abertura, é necessário estar conectado à internet.

### Usar uma cópia local

1. Baixe ou clone este repositório e mantenha a estrutura de pastas intacta.
2. Abra `index.html` em um navegador atual, como Edge, Chrome ou Firefox.

Não é necessário instalar Node.js, VS Code ou outra ferramenta. A biblioteca de exportação para Word e os arquivos de fonte estão incluídos no repositório.

## Dados e armazenamento

Os registros ficam no armazenamento local do navegador (`localStorage`). Eles não são sincronizados automaticamente entre navegadores, perfis de navegador ou computadores. O armazenamento usado pela cópia local também é separado daquele usado pelo GitHub Pages.

Exporte um backup JSON para guardar uma cópia ou transferir os dados. Restaurar um backup substitui os registros locais atuais pelos dados do arquivo escolhido; guarde uma cópia antes de restaurar se quiser manter o estado atual.

## Créditos

Meu agradecimento ao pessoal da [QAzando](https://qazando.com.br/), escola de Quality Assurance, pelos conhecimentos e conceitos aprendidos no curso que vêm contribuindo para a construção deste caderno. O Caderno de QA é um projeto independente, criado como ferramenta de apoio aos meus estudos e à organização de testes.

## Estrutura do projeto

```text
.
├── index.html                 # Aplicação
├── assets/
│   ├── css/fonts.css          # Declarações das fontes locais
│   └── fonts/                 # Arquivos de fonte
├── vendor/docx/               # Biblioteca de exportação para Word
└── third-party-licenses/      # Licenças das dependências incluídas
```

## Dependências e licenças

As licenças da biblioteca `docx` e das fontes Inter e Space Grotesk estão disponíveis em [`third-party-licenses`](third-party-licenses/).
