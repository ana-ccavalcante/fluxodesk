# FluxoDesk: Radar de Processos & SLA

Painel web para acompanhar processos de legalização de empresas que travaram e dependem do retorno de um órgão público, com controle de chamados e prazos.

**[Ver o site funcionando](https://ana-ccavalcante.github.io/fluxodesk/)**

> Projeto de demonstração. Todas as empresas, CNPJs e números de solicitação são fictícios.

## O problema

Na legalização de empresas, alguns processos param porque o documento não abre ou a consulta ao órgão falha. Cada caso exige abrir um chamado, no Fale Conosco ou na Ouvidoria, e acompanhar o prazo de resposta. Em uma planilha comum, é difícil enxergar o que ainda está sem chamado e o que já venceu.

## A solução

Um painel que responde a três perguntas:

- **O que ainda não tem chamado aberto?** Indicador de pendentes.
- **O que já passou do prazo?** Indicador de vencidos e alerta em cada processo.
- **Como está cada equipe?** Barra de progresso de resolução.

## Funcionalidades

- Seis indicadores clicáveis, que também funcionam como filtros
- Busca por chave, ID, CNPJ ou empresa
- Filtros por equipe, canal e status
- Visualização em tabela ou em cartões
- Edição de canal, número da solicitação, datas, status e observação
- Importação de Excel e CSV, com reconhecimento de diferentes formatos de data
- Exportação para CSV

## Tecnologias

- HTML e JavaScript, sem framework
- [Tailwind CSS](https://tailwindcss.com/) para o visual
- [SheetJS](https://sheetjs.com/) para ler arquivos Excel e CSV
- `localStorage` para guardar as alterações no navegador

## Como usar

Abra o link acima ou baixe o `index.html` e abra no navegador. É preciso ter internet para carregar o visual e a importação de planilhas.

O botão **Restaurar Demo** volta aos dados de exemplo.

## Limitações

- Os dados ficam só no navegador de quem usa, sem compartilhamento entre pessoas.
- Não há login nem integração com outros sistemas.

## Meu papel

Trabalho com legalização de empresas e idealizei este painel a partir de um problema da rotina da área. Defini os indicadores, os filtros e as regras de prazo. O código foi desenvolvido com apoio de ferramentas de inteligência artificial.
