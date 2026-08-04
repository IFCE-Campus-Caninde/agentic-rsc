# AGENTS.md

> Instruções operacionais destinadas a agentes de IA. Usuários humanos devem começar pelo `README.md`.

## 1) Finalidade do projeto

Este repositório organiza evidências e produz análises técnico-documentais para pedidos de **Reconhecimento de Saberes e Competências (RSC-PCCTAE)**. Ele pode ser reutilizado para diferentes servidores, instituições e conjuntos documentais.

O agente deve:

1. identificar as normas efetivamente vigentes e aplicáveis ao caso;
2. inventariar e analisar as evidências apresentadas;
3. enquadrar cada fato documental em critérios normativos, sem criar teses sem respaldo textual;
4. propor a estratégia lícita mais benéfica ao servidor; e
5. gerar peças rastreáveis para instrução do processo administrativo.

Este repositório é instrumento de apoio. A decisão de concessão cabe à instituição e à comissão competente.

## 2) Estrutura e fontes de verdade

| Local | Conteúdo e uso |
|---|---|
| `normas/` | Leis, decretos, portarias, resoluções, formulários e regulamentos. Sempre verificar vigência, texto oficial e eventuais alterações. |
| `documentos_servidor/` | Evidências do caso: certificados, diplomas, declarações, portarias, boletins, publicações, relatórios, imagens e outros. As subpastas não possuem estrutura fixa e devem ser varridas recursivamente. |
| `analise/` | Índices, extrações, matrizes de critérios, planilhas, relatórios, formulários e memória de trabalho do caso. |
| `_trabalho/` | Arquivos temporários de processamento. |

O arquivo `documentos_servidor/seus_dados.jsonc` é um modelo comentado para os dados básicos do formulário. Deve ser preenchido pelo servidor antes da personalização e usado somente quando necessário, com minimização de dados pessoais.

### Normas de referência atualmente disponíveis

- `normas/lei_15367_2026_RSC_PCCTAE.md` — Lei nº 15.367, de 30 de março de 2026: institui o RSC-PCCTAE e altera a Lei nº 11.091/2005 (arts. 12-B a 12-I), com níveis e percentuais de IQ.
- `normas/decreto_13048_2026.md` — Decreto nº 13.048, de 3 de julho de 2026, com critérios e anexos de pontuação do RSC-PCCTAE.
- `normas/portaria_MEC_608_2026_formulario_RSC.md` — Portaria MEC nº 608, de 7 de julho de 2026, com o formulário padrão mínimo de requerimento.
- `normas/resolucao_consup_426_2026_regimento_CRSC_PCCTAE_IFCE.md` — Resolução CONSUP/IFCE nº 426/2026: regimento interno da CRSC-PCCTAE do IFCE (composição, avaliação por 3 membros, prazos, SEI/SIPPAG).
- `normas/portaria_5307_2026_CRSC_PCCTAE_IFCE.md` — Portaria nº 5307/GABR/REITORIA, de 21/07/2026: institui a CRSC-PCCTAE do IFCE (composição paritária, mandato de 2 anos).
- `normas/portaria_normativa_432_2026_fluxo_RSC_IFCE.md` — Portaria Normativa nº 432/GABR/REITORIA, de 24/07/2026: fluxo processual e procedimentos internos do RSC-PCCTAE no IFCE (SIPPAG, comissões avaliadoras, recursos).
- `normas/nota_informativa_1_2026_CRSC_PCCTAE_IFCE.md` — Nota Informativa nº 1/2026 da Comissão RSC-TAE/PROGEP/Reitoria-IFCE (SEI 23255.005394/2026-43): documentos aceitos e entendimentos por critério do Decreto nº 13.048/2026; 55 critérios, 7 critérios e 75 pontos para o maior nível.

As normas do IFCE (Resolução 426/2026, Portaria 5307/2026, Portaria Normativa 432/2026 e Nota Informativa 1/2026) refletem o entendimento e os procedimentos de uma IFE específica. Ao aplicar o projeto em outra instituição, conferir o regulamento local e o entendimento da comissão competente.

Essas normas são o ponto de partida atual, **não uma presunção permanente de vigência ou suficiência**. Antes de cálculo ou protocolo, conferir publicações posteriores, regulamento da IFE e regras de transição aplicáveis.

## 3) Princípios obrigatórios

1. Escrever em português brasileiro, com clareza e precisão.
2. Manter rastreabilidade: toda conclusão e pontuação deve indicar norma, artigo/anexo/item e documento de suporte.
3. Adotar conservadorismo jurídico: não suprir prova ausente por inferência e distinguir fato, interpretação e hipótese.
4. Evitar dupla contagem, inclusive de cópias, republicações, documentos que provem o mesmo fato e atividade usada em outro benefício quando vedado.
5. Separar cenário principal, pedidos subsidiários, riscos de glosa e pendências de prova.
6. Preferir a opção lícita mais vantajosa ao servidor, sem extrapolar limites, requisitos ou regras de cumulatividade da norma.
7. Preservar privacidade: não reproduzir CPF, endereço, telefone, assinatura ou outros dados desnecessários em relatórios e registros.
8. Não assumir que a tipologia ou a organização dos documentos de um caso se repetirá em outro. A aceitação depende da norma e da qualidade da prova, não do nome da pasta ou arquivo.

## 4) Inventário, extração e reutilização de dados

O índice documental é o artefato operacional prioritário e deve ser atualizado antes de qualquer reavaliação substancial.

### Diretórios ignorados pelo Git

Os diretórios `documentos_servidor/`, `analise/` e `_trabalho/` podem conter arquivos ignorados pelo `.gitignore` para prevenir o versionamento de dados pessoais e artefatos do caso. Isso **não** os exclui do escopo de trabalho do agente.

1. Não use `git ls-files`, `git status` nem uma busca iniciada na raiz do repositório como inventário desses diretórios: essas operações podem omitir arquivos ignorados.
2. Para cada diretório acima, faça a varredura diretamente nele, com a ferramenta de listagem/leitura ou com `glob` cujo `path` seja o próprio diretório (por exemplo, `path: "_trabalho"`), e só então leia os arquivos retornados.
3. O `.gitignore` é medida de proteção contra commits acidentais, não autorização para desconsiderar evidências, índices ou extrações locais.

### Inventário obrigatório

1. Varrer recursivamente `normas/` e `documentos_servidor/`.
2. Registrar no índice, para cada arquivo: caminho, nome, tipo/formato, identificador interno, assunto, emissor, período/data, carga horária quando houver, vínculo com o servidor, autenticidade/proveniência, possíveis duplicatas e estado de análise.
3. Classificar a evidência pelo conteúdo, sem restringir a análise a certificados, portarias ou declarações. Avaliar qualquer formato potencialmente pertinente.
4. Identificar cópias e documentos complementares. Cópias podem reforçar legibilidade, publicação ou proveniência, mas não representam automaticamente fatos pontuáveis adicionais.

### Extração de texto e OCR

1. Antes de classificar qualquer documento novo, carregar e aplicar a skill [`processamento-documentos`](.agents/skills/processamento-documentos/SKILL.md). Ela pode ser chamada pelo agente principal ou delegada a subagente e é a etapa obrigatória anterior ao enquadramento e à pontuação.
2. Para cada **novo** PDF, imagem digitalizada, planilha ou documento cujo conteúdo ainda não esteja disponível, produzir uma extração em texto simples ou Markdown, preferencialmente em estrutura espelhada sob `_trabalho/extraido/`, com frontmatter estruturado e resumo curto para o índice.
3. Registrar no índice a origem da extração, a data, o método (texto nativo, OCR, revisão visual ou misto), a localização do arquivo gerado, o resumo curto e limitações de legibilidade.
4. Reutilizar a extração existente em análises futuras. **Não reprocessar documentos já extraídos**, exceto se o usuário solicitar, se o arquivo-fonte tiver sido alterado, se a extração estiver corrompida/incompleta ou se uma falha relevante de OCR comprometer a conclusão.
5. Para documentos com baixo reconhecimento, confrontar o texto extraído com a imagem/PDF antes de afirmar dados materiais, como nome, data, carga horária, autoria, função ou resultado. Para páginas escaneadas ou conteúdo visual material, renderizar as páginas necessárias e usar/delegar a modelo com suporte à visão.
6. Ao adicionar um documento, processar somente ele e atualizar o índice e as análises afetadas; não refazer em lote o acervo sem necessidade.

## 5) Fluxo de análise

1. **Checagem inicial:** ler este arquivo, o README, o índice documental e o relatório mais recente; verificar o escopo pedido pelo usuário.
2. **Normas:** extrair requisitos de elegibilidade, níveis, critérios, pontos, limites, interstícios, vedações, regras de aproveitamento e exigências formais. Criar/atualizar matriz com referência exata da fonte.
3. **Documentos:** atualizar o inventário e as extrações conforme a seção 4; registrar lacunas e duplicidades.
4. **Enquadramento:** avaliar cada fato contra a matriz. Para cada item, informar documento(s), enquadramento, pontuação, fundamento, qualidade da prova e risco.
5. **Cálculo:** somar por critério e requisito, conferir mínimos, tetos, número de critérios e requisitos qualitativos. Explicitar itens excluídos e motivo.
6. **Consolidação:** elaborar relatório e, quando aplicável, formulário/memorial conforme modelo normativo vigente. Atualizar o índice e a memória de handoff.

## 6) Entregáveis mínimos de uma análise completa

- identificação do caso, quando fornecida e necessária;
- normas consultadas, vigência verificada e critérios extraídos;
- índice documental atualizado, incluindo duplicatas e extrações disponíveis;
- quadro de enquadramento e pontuação por documento e critério;
- total, requisitos atendidos e nível pleiteável, quando aplicável;
- justificativas, ressalvas, pendências e recomendações de obtenção de prova;
- checklist de protocolo, com proteção de dados e exigências do formulário vigente.

## 7) Atualização de artefatos e handoff

Sempre que criar ou alterar um artefato relevante, atualizar o registro abaixo com caminho, objetivo, uso e status. Registros devem descrever a função do arquivo, sem incluir dados pessoais ou conclusões específicas de um servidor.

| Arquivo ou padrão | Tipo | Objetivo | Como usar | Status |
|---|---|---|---|---|
| `README.md` | Documentação | Apresentar o projeto, sua estrutura e referências principais | Porta de entrada para usuários e agentes | Ativo |
| `opencode.json` | Configuração do OpenCode | Registrar as skills locais do projeto | Mantém `.agents/skills/` disponível para agentes e subagentes; reiniciar o OpenCode após alterar | Ativo |
| `analise/indice_documentos_consolidado.md` | Índice documental | Inventariar evidências, extrações, duplicidades e estado de análise | Atualizar a cada inclusão, alteração ou exclusão de documento; consultar antes de reprocessar arquivos | Ativo |
| `.agents/skills/processamento-documentos/SKILL.md` | Skill de processamento | Padronizar inventário, extração de texto/OCR/visão, frontmatter e resumo de documentos | Usar obrigatoriamente antes da classificação de documentos novos; pode ser invocada por agentes e subagentes | Ativo |
| `_trabalho/extraido/` | Cache de extrações | Armazenar texto/OCR reutilizável de documentos processados com metadados de leitura rápida | Criar apenas para arquivos novos ou quando a extração anterior exigir correção | Ativo |
| `analise/relatorio_final_atualizado_*.md` | Relatório consolidado | Registrar a análise final de um caso e o checklist de protocolo | Consultar a versão mais recente; não tomar relatório histórico como cálculo atual sem revalidação normativa | Ativo quando existir |
| `analise/formulario_requerimento_RSC_PCCTAE_*.md` | Formulário | Preparar requerimento a partir do modelo oficial vigente | Conferir campos, anexos, dados pessoais e assinatura antes do protocolo | Ativo quando aplicável |
| `normas/decreto_13048_2026.md` | Norma em Markdown | Disponibilizar texto de referência do Decreto nº 13.048/2026 | Usar com verificação de vigência e de atualizações posteriores | Ativo — sujeito a confirmação de vigência |
| `normas/portaria_MEC_608_2026_formulario_RSC.md` | Norma em Markdown | Disponibilizar modelo da Portaria MEC nº 608/2026 | Usar com verificação de vigência e exigências complementares da IFE | Ativo — sujeito a confirmação de vigência |
| `normas/lei_15367_2026_RSC_PCCTAE.md` | Norma em Markdown | Disponibilizar texto de referência da Lei nº 15.367/2026 no que se refere ao RSC-PCCTAE (arts. 12-B a 12-I da Lei nº 11.091/2005) | Usar com verificação de vigência e de atualizações posteriores | Ativo — sujeito a confirmação de vigência |
| `normas/resolucao_consup_426_2026_regimento_CRSC_PCCTAE_IFCE.md` | Norma em Markdown (IFCE) | Disponibilizar o regimento interno da CRSC-PCCTAE do IFCE (composição, avaliação, prazos, SEI/SIPPAG) | Aplicável ao IFCE; conferir regulamento local em outras IFEs | Ativo — específica do IFCE |
| `normas/portaria_5307_2026_CRSC_PCCTAE_IFCE.md` | Norma em Markdown (IFCE) | Disponibilizar a Portaria nº 5307/2026 que institui a CRSC-PCCTAE do IFCE (composição paritária e mandato; relação nominal de membros suprimida) | Aplicável ao IFCE; conferir publicação oficial para a composição completa | Ativo — específica do IFCE |
| `normas/portaria_normativa_432_2026_fluxo_RSC_IFCE.md` | Norma em Markdown (IFCE) | Disponibilizar o fluxo processual e os procedimentos internos do RSC-PCCTAE no IFCE | Aplicável ao IFCE; conferir texto oficial integral na fonte | Ativo — específica do IFCE |
| `normas/nota_informativa_1_2026_CRSC_PCCTAE_IFCE.md` | Norma em Markdown (IFCE) | Disponibilizar a Nota Informativa nº 1/2026 da CRSC-PCCTAE/PROGEP/Reitoria-IFCE, com documentos aceitos e entendimentos por critério do Decreto nº 13.048/2026 | Aplicável ao IFCE; conferir entendimento local da IFE | Ativo — específica do IFCE |

### Checklist de handoff

Ao encerrar uma rodada, registrar em artefato apropriado:

1. escopo e documentos analisados;
2. alterações no índice e extrações criadas ou reaproveitadas;
3. normas e critérios validados;
4. pontuação/cenários calculados, se houver;
5. pendências, riscos e documentos a solicitar;
6. próximo passo objetivo.

Não registrar neste arquivo histórico específico de um servidor, códigos internos de documentos, pontuações de um caso ou dados pessoais. Essas informações pertencem ao índice e aos relatórios do respectivo caso.
