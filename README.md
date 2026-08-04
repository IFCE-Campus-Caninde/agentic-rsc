# agentic-rsc

O **agentic-rsc** é um assistente para organizar e instruir pedidos de **Reconhecimento de Saberes e Competências (RSC)** de servidores técnico-administrativos em educação (TAE/PCCTAE). Ele ajuda a inventariar evidências, ler normas, identificar documentos relevantes, organizar a fundamentação e preparar relatórios e requerimentos rastreáveis.

> É uma ferramenta de apoio. A decisão sobre o RSC cabe à instituição e à comissão competente; valide o resultado antes de assinar ou protocolar qualquer peça.

## Para quem é este projeto

Use este projeto se você é servidor, representante ou profissional de apoio e deseja reunir a documentação de um caso de RSC de forma organizada para análise por um agente de IA. Não é necessário organizar os arquivos por categorias predefinidas: o agente examinará as subpastas e o conteúdo dos documentos.

## Como começar

1. **Revise as normas.** Confira os documentos em `normas/` e acrescente o regulamento da sua instituição, comunicados e normas posteriores que se apliquem ao seu caso.
2. **Preencha seus dados.** Edite `documentos_servidor/seus_dados.jsonc`. Os comentários indicam o que preencher conforme o formulário da Portaria MEC nº 608/2026. Informe somente dados necessários.
3. **Adicione as evidências.** Coloque certificados, diplomas, portarias, declarações, boletins, publicações, relatórios ou outros comprovantes em `documentos_servidor/`. Você pode criar as subpastas que desejar.
4. **Peça a análise.** Informe ao agente que os documentos foram adicionados e solicite inventário, processamento e análise para RSC. Ele deve extrair o conteúdo de novos arquivos, atualizar o índice e só então avaliar o enquadramento e a pontuação.
5. **Revise o resultado.** Consulte os arquivos gerados em `analise/`: índice documental, matriz de critérios, relatório, formulário e checklist. Confirme dados, documentos, cálculos, pendências e exigências da sua instituição antes do protocolo.

## O que o agente deve entregar

Em uma análise completa, espere receber:

- inventário dos arquivos, com identificação de cópias, lacunas e qualidade da prova;
- texto extraído dos documentos para evitar leituras repetidas de PDFs e imagens;
- requisitos normativos e critérios aplicáveis, com referência à fonte;
- quadro de enquadramento e pontuação por documento;
- cenários, riscos de glosa, pendências de prova e recomendações;
- relatório e, quando aplicável, formulário de requerimento para conferência e assinatura.

O agente não deve tratar nomes de arquivo ou de pasta como prova suficiente, pontuar cópias duas vezes nem preencher lacunas de prova por suposição.

## Estrutura do projeto

```text
normas/                 Normas, formulários e regulamentos aplicáveis
documentos_servidor/    Seus dados básicos e documentos comprobatórios
analise/                Índice, matrizes, relatório, formulário e checklist do caso
AGENTS.md               Instruções operacionais destinadas ao agente de IA
```

Os documentos podem estar em qualquer subpasta de `documentos_servidor/`; mantenha nomes de arquivos claros quando possível. Cópias e republicações podem reforçar a proveniência, mas em regra não representam fatos adicionais para pontuação.

## Normas de referência disponíveis

- [Lei nº 15.367, de 30 de março de 2026](normas/lei_15367_2026_RSC_PCCTAE.md): institui o RSC-PCCTAE e altera a Lei nº 11.091/2005, com os níveis e percentuais de IQ.
- [Decreto nº 13.048, de 3 de julho de 2026](normas/decreto_13048_2026.md): critérios, procedimentos e anexos de pontuação do RSC-PCCTAE.
- [Portaria MEC nº 608, de 7 de julho de 2026](normas/portaria_MEC_608_2026_formulario_RSC.md): formulário padrão mínimo de requerimento.
- [Resolução CONSUP/IFCE nº 426, de 16 de julho de 2026](normas/resolucao_consup_426_2026_regimento_CRSC_PCCTAE_IFCE.md): regimento interno da CRSC-PCCTAE do IFCE.
- [Portaria nº 5307/GABR/REITORIA, de 21 de julho de 2026](normas/portaria_5307_2026_CRSC_PCCTAE_IFCE.md): institui a CRSC-PCCTAE do IFCE.
- [Portaria Normativa nº 432/GABR/REITORIA, de 24 de julho de 2026](normas/portaria_normativa_432_2026_fluxo_RSC_IFCE.md): fluxo processual e procedimentos internos do RSC-PCCTAE no IFCE.
- [Nota Informativa nº 1/2026 da CRSC-PCCTAE do IFCE](normas/nota_informativa_1_2026_CRSC_PCCTAE_IFCE.md): documentos aceitos e entendimentos por critério do Decreto nº 13.048/2026.

Esses arquivos são referências iniciais. As normas do IFCE refletem o entendimento e os procedimentos de uma instituição específica; em outra IFE, confira o regulamento local. Antes do protocolo, confirme a vigência, as regras de transição e eventuais exigências complementares da sua Instituição Federal de Ensino.

## Privacidade e uso responsável

Evidências funcionais e dados do formulário podem conter dados pessoais. Restrinja o acesso aos arquivos e inclua apenas o necessário para o pedido.

> **Atenção sobre dados pessoais:** caso faça um fork deste repositório, não publique documentos, análises, extrações nem o conteúdo preenchido de `seus_dados.jsonc` sem anonimização adequada. A responsabilidade pela divulgação é de quem publica o material.

O autor não se responsabiliza pelo mau uso da ferramenta, por conclusões adotadas sem validação humana competente ou pela divulgação indevida de informações. O uso de LLMs e demais serviços de IA está condicionado às políticas de privacidade, retenção e tratamento de dados do serviço escolhido. Antes de enviar documentos a um serviço externo, avalie a necessidade, minimize dados pessoais e verifique a conformidade com as regras aplicáveis.

## Uso da documentação interna

Este README explica o uso do projeto por pessoas. As instruções técnicas e obrigatórias para agentes de IA estão em [AGENTS.md](AGENTS.md). Não é necessário editar esse arquivo para iniciar um novo caso.
