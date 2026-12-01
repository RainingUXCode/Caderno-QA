# Caderno de QA

Aplicação web offline para organizar testes de qualidade, registrar problemas e gerar relatórios editáveis em Word.

## Como usar

1. Baixe ou clone este repositório.
2. Mantenha a estrutura de pastas intacta.
3. Abra o arquivo `index.html` em um navegador atual, como Edge, Chrome ou Firefox.
4. Abra as **Configurações do projeto** pela engrenagem no cabeçalho para informar o projeto, o perfil de testes e, se desejar, o nome padrão do testador.

Não é necessário instalar Node.js, VS Code ou qualquer outra ferramenta. As fontes e a biblioteca de exportação para Word estão incluídas para que a aplicação funcione sem internet.

## Recursos

- Perfis de checklist para Jogos, Web, Mobile, API, Desktop e um checklist Personalizado.
- Categorias funcionais por perfil, com opção independente de camada técnica e detalhes de ambiente.
- Registro de bugs, observações, ideias e dúvidas, com contexto, reprodução e evidências.
- Histórico diário e controle de horas.
- Relatórios parciais e semanais.
- Cópia do relatório em texto e exportação para Word editável.
- Backup e restauração dos dados em JSON.
- Tema claro e escuro, com layout responsivo.

## Armazenamento dos dados

Os dados são salvos somente no `localStorage` do navegador utilizado. Abrir a aplicação em outro navegador, perfil ou computador não transfere os registros automaticamente. Use a função de backup em JSON regularmente e restaure o arquivo quando precisar migrar os dados.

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
