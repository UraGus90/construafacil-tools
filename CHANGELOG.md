# Changelog

Todas as mudanças relevantes desta extensão são documentadas aqui.
O formato segue, em linhas gerais, o [Keep a Changelog](https://keepachangelog.com/pt-BR/1.0.0/)
e o versionamento segue o [SemVer](https://semver.org/lang/pt-BR/).

## [1.4.1] - 2026-12-02
### Corrigido
- **Arquivos repetidos no lugar das partes ao baixar em lote.** Em projetos
  divididos em partes, o ZIP trazia `arquivo.part1.rar`, `arquivo.part1 (1).rar`,
  `arquivo.part1 (2).rar`… em vez de `part1`, `part2`, `part3`: com vários anexos
  pedidos ao mesmo tempo, o sistema devolvia o arquivo de outra linha. Agora cada
  arquivo recebido é conferido pelo nome contra a coluna "Nome do arquivo" da
  própria linha (e pelo conteúdo, contra as demais). Se houver troca, todos os
  anexos são baixados de novo, um por vez, e conferidos outra vez; o que continuar
  trocado fica fora do ZIP e é listado no aviso final, com o nome que o sistema
  devolveu.

### Alterado
- Quando o sistema troca arquivos com downloads simultâneos, o campo
  **Downloads simultâneos** passa sozinho para 1 e o usuário é avisado.
- O valor de **Downloads simultâneos** passa a ficar salvo entre as páginas.
- O nome esperado de cada anexo é lido da linha da tabela mesmo quando o botão de
  download está numa tabela de leiaute dentro da célula "Ações".

## [1.4.0] - 2026-08-07
### Alterado
- **Geração do ZIP muito mais rápida.** Os anexos passam a ser buscados em
  paralelo (4 por vez, em vez de um a um) e o intervalo fixo de 120 ms entre as
  requisições foi removido. Em solicitações com muitos anexos o tempo total deixa
  de crescer com a soma das esperas de rede.
- O código de verificação (CRC) de cada anexo agora é calculado assim que ele
  chega, enquanto os outros ainda estão baixando, e o `.zip` é montado direto das
  suas partes — sem copiar todo o conteúdo para um buffer único antes de salvar.
  A etapa "Compactando…" ficou praticamente instantânea e o consumo de memória
  com anexos grandes caiu.
- A mensagem final informa o tempo total ("ZIP gerado com N arquivo(s) em X,Ys").

### Adicionado
- Campo **Downloads simultâneos** no painel (1 a 8, padrão 4). Reduzir para 1
  reproduz o comportamento sequencial das versões anteriores.
- Nova tentativa automática, um a um, dos anexos que falharem durante a busca em
  paralelo — o sistema é antigo e pode recusar requisições simultâneas.

## [1.3.0] - 2026-06-11
### Adicionado
- Ordenação por data no filtro das colunas de data: botões
  **⬇ Mais novo → antigo** e **⬆ Antigo → novo**, para analisar em ordem
  crescente ou decrescente. Linhas sem data válida vão para o fim;
  a ordenação respeita o filtro De/Até vigente.

## [1.2.0]
### Adicionado
- Download de todos os anexos selecionados em um **único arquivo .zip**
  (gerador próprio, sem dependências), aumentando a produtividade.
- Modo reserva "Baixar um a um (sem ZIP)" com intervalo ajustável.

## [1.1.0]
### Adicionado
- **Gravação automática em arquivo** (.csv) via File System Access API:
  escolhe-se o arquivo uma vez e cada registro é anexado automaticamente.
- Seleção de anexos por linha (caixinhas) com "Baixar todos" / "Baixar
  selecionados".

## [1.0.0]
### Adicionado
- Filtros estilo Excel nas tabelas (texto e período de data).
- Produtividade do órgão com relatório mensal e exportação em CSV.
- Relatório da tabela atual agrupado por coluna.
