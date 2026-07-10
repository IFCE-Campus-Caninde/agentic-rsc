---
name: processamento-documentos
description: Use ao receber documentos novos em documentos_servidor/ ou normas/ para inventariar, extrair texto/OCR, gerar Markdown reutilizável e produzir resumo estruturado antes de qualquer classificação ou pontuação RSC. Pode ser invocada pelo agente principal ou por subagentes.
---

# Processamento de documentos para RSC

Esta skill é a etapa obrigatória entre a entrada do arquivo e a classificação documental/pontuação. Seu objetivo é tornar o conteúdo pesquisável, verificável e reutilizável, sem concluir enquadramento normativo nem atribuir pontos.

## Escopo e regras de processamento

1. Varra recursivamente o escopo solicitado em `documentos_servidor/` e, quando necessário, `normas/`.
2. `documentos_servidor/`, `analise/` e `_trabalho/` podem ser ignorados pelo Git e ainda assim fazem parte do caso. Não use `git ls-files`, `git status` ou uma busca iniciada na raiz do repositório para inventariá-los: esses meios podem ocultar arquivos ignorados. Varra cada diretório diretamente; ao usar `glob`, defina o `path` como o próprio diretório-alvo (por exemplo, `path: "_trabalho"`), antes de ler os arquivos encontrados.
3. Consulte primeiro `analise/indice_documentos_consolidado.md` e `_trabalho/extraido/` diretamente para identificar arquivos já processados e reutilizar o resultado existente.
4. Processe somente arquivos novos, alterados ou explicitamente indicados pelo usuário. Não reexecute extração/OCR de arquivos já processados, exceto se a fonte mudou, a extração estiver insuficiente/corrompida, houver falha material ou o usuário solicitar.
5. Não classifique para RSC, não calcule pontos e não infira fatos que o arquivo não demonstre. Limite-se a descrição documental, proveniência, legibilidade e conteúdo verificável.
6. Dados pessoais devem ser minimizados no resumo e no handoff. Preserve no texto extraído apenas o que for indispensável para identificar/autenticar o documento; não replique CPF, endereço, telefone, assinatura ou QR code em sínteses.

## Saídas obrigatórias por arquivo

Para cada fonte processada, criar uma extração em Markdown no caminho espelhado:

```text
_trabalho/extraido/<caminho-relativo-da-fonte>.<extensao>.md
```

Exemplo: `documentos_servidor/evidencias/ato.pdf` gera `_trabalho/extraido/documentos_servidor/evidencias/ato.pdf.md`.

Quando uma única fonte reunir documentos autônomos (por exemplo, um PDF que contenha certificado, declaração e publicação distintos), priorize extrações Markdown separadas por subdocumento. O Markdown do arquivo principal passa a funcionar como índice do conjunto, com a lista dos subdocumentos, seus intervalos de páginas e links/caminhos para as extrações individuais. Não separe páginas que comprovadamente formem frente e verso, anexos, histórico ou continuação do mesmo documento.

Nomeie as extrações filhas de forma estável e ordenável, por exemplo:

```text
_trabalho/extraido/documentos_servidor/evidencias/ato.pdf.subdocumento-01.md
_trabalho/extraido/documentos_servidor/evidencias/ato.pdf.subdocumento-02.md
```

Cada extração filha deve ter seu próprio frontmatter e incluir, além dos campos aplicáveis abaixo, `fonte_principal`, `paginas_fonte_principal` e `identificador_subdocumento`. Exemplo: `fonte_principal: documentos_servidor/evidencias/ato.pdf`, `paginas_fonte_principal: "3-4"` e `identificador_subdocumento: subdocumento-02`. O `sha256` permanece o da fonte principal; não atribua hash fictício a um intervalo de páginas.

Todo Markdown processado começa com frontmatter YAML compacto. Ele é a fonte de leitura rápida pelo agente principal e deve conter somente valores comprovados ou `não identificado`:

```yaml
---
fonte: documentos_servidor/evidencias/ato.pdf
sha256: <hash-da-fonte>
processado_em: AAAA-MM-DD
metodo: texto_nativo | ocr | revisao_visual | misto
legibilidade: alta | media | baixa
tipo_documental: certificado | diploma | declaracao | portaria | boletim | relatorio | publicacao | imagem | outro
resumo_indice: "Declaração de participação em projeto; emissor, período e carga horária identificados."
emissor: <nome ou não identificado>
data_documento: AAAA-MM-DD | não identificado
periodo: <período ou não identificado>
carga_horaria: <valor ou não identificado>
servidor_identificado: sim | nao | nao_confirmado
autenticidade_proveniencia: <assinatura, publicação, código verificador, URL, ou não identificado>
duplicata_potencial_de: <caminho ou nenhum>
limitacoes: <nenhuma ou descrição curta>
---
```

Após o frontmatter, usar as seções `# Transcrição/extração`, `## Elementos verificáveis` e `## Observações de legibilidade`. Distinguir texto extraído de anotações do processador. Para documentos multipágina, indicar a página de cada elemento relevante. No índice de uma fonte composta, usar também `## Subdocumentos identificados`, com identificador, tipo, páginas e caminho da extração filha; se os limites forem incertos, registrar isso e manter o conjunto sem segmentação artificial.

O campo `resumo_indice` deve ter no máximo 240 caracteres e informar: tipo documental, fato central, emissor/período ou data e principal atributo mensurável (por exemplo, carga horária), quando existir. Ele deve permitir a triagem do índice sem abrir a extração.

## Estratégia de extração por formato

1. **PDF com camada de texto:** extrair texto nativo primeiro (por exemplo, `pdftotext` ou biblioteca PDF). Conferir se a saída contém conteúdo material suficiente e preservar marcação de página. Antes da consolidação, verificar se o PDF é composto por documentos autônomos; quando os limites forem verificáveis, aplicar a segmentação prevista em `Saídas obrigatórias por arquivo`.
2. **PDF escaneado, imagem ou PDF com texto deficiente:** renderizar apenas as páginas necessárias em imagem com resolução legível (idealmente 200–300 DPI). Solicitar ou delegar a um agente/modelo com suporte à visão a leitura das imagens. A transcrição visual deve registrar páginas examinadas e trechos incertos.
3. **PDF híbrido:** aproveitar texto nativo nas páginas legíveis e usar visão apenas nas páginas sem camada útil, carimbos, verso, tabelas ou assinaturas relevantes.
4. **Planilhas, DOCX, HTML e texto:** usar o extrator nativo apropriado e preservar a estrutura útil (abas, títulos, tabelas e cabeçalhos). Não converter em imagem sem necessidade.
5. **Imagens de frente e verso ou conjunto documental:** registrar a relação entre os arquivos e tratá-los como partes de uma única evidência quando comprovarem o mesmo ato. Não presumir duplicidade apenas por nomes parecidos.

## Controle de qualidade

- Calcular `sha256` da fonte antes de registrar o processamento. Se o hash for o mesmo, reutilizar a extração anterior.
- Validar visualmente nomes, datas, carga horária, função, autoria, resultados e códigos de autenticação sempre que o OCR/texto for incerto.
- Nunca apresentar um campo ilegível como fato. Use `não identificado`, `ilegível` ou `a confirmar` e descreva a limitação.
- Procurar duplicatas por hash quando possível; quando o hash diferir, comparar emissor, data, objeto, número do ato, páginas e conteúdo. Registrar se a relação é cópia, republicação, complemento ou indeterminada.
- Não incluir dados pessoais desnecessários no frontmatter, no resumo ou na resposta ao agente principal.

## Atualização do índice e resposta de handoff

Após criar ou reaproveitar extrações, atualizar `analise/indice_documentos_consolidado.md` para cada arquivo afetado com caminho, tipo, `resumo_indice`, metadados úteis, método/local da extração, hash ou referência de controle, qualidade, duplicidade e estado `processado — aguarda classificação`. Para fonte composta, registre o arquivo principal como conjunto e cada subdocumento como entrada própria, indicando o intervalo de páginas e o caminho da extração filha. Os subdocumentos não são fatos adicionais por si só: a classificação posterior deve verificar duplicidade e complementaridade.

Ao concluir, responda ao agente solicitante em formato curto:

```text
Processados: <quantidade> | Reaproveitados: <quantidade> | Pendentes: <quantidade>
- <caminho> [páginas <intervalo, se subdocumento>]: <tipo_documental>; <resumo_indice>; extração: <caminho>; confiança: <alta/média/baixa>.
Pendências: <arquivos ilegíveis, necessidade de visão, ou nenhuma>.
```

O agente principal deve consumir primeiro esse handoff e o frontmatter das extrações; abrir a transcrição integral apenas para a classificação, conferência ou resolução de ambiguidades.
