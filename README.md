# agentic-rsc

**agentic-rsc** é um assistente para organização, leitura e análise técnico-documental de pedidos de **Reconhecimento de Saberes e Competências (RSC)** de servidores técnico-administrativos em educação (TAE/PCCTAE). Ele apoia o inventário e processamento de evidências, a extração de requisitos normativos, o enquadramento dos fatos comprovados, a prevenção de dupla contagem e a elaboração rastreável de relatórios e requerimentos.

> Este material é apoio técnico-documental e não substitui a análise da Comissão de RSC, da instituição de lotação ou orientação jurídica.

## Organização

```text
normas/                 Normas e formulários oficiais aplicáveis
documentos_servidor/    Evidências do servidor, organizadas livremente em subpastas
analise/                Índices, enquadramentos, relatório e formulário preenchido
AGENTS.md               Procedimentos operacionais e histórico de continuidade
```

Os documentos em `documentos_servidor/` devem ser examinados **recursivamente**. Cópias presentes em `documentos_boletins/` servem para comprovar publicação e proveniência; não devem ser pontuadas novamente.

## Referências principais

- [Decreto nº 13.048, de 3 de julho de 2026](normas/decreto_13048_2026.md): critérios, procedimentos e anexos de pontuação do RSC-PCCTAE.
- [Portaria MEC nº 608, de 7 de julho de 2026](normas/portaria_MEC_608_2026_formulario_RSC.md): modelo padrão mínimo de formulário de requerimento.

## Uso em um novo caso

1. Inclua normas e regulamentos institucionais aplicáveis em `normas/`.
2. Preencha `documentos_servidor/seus_dados.jsonc` com os dados básicos do formulário da Portaria MEC nº 608/2026. O agente usa essas informações para identificar corretamente o servidor nos documentos e preparar as peças; revise todos os dados antes do protocolo.
3. Adicione as evidências do servidor em `documentos_servidor/`; proteja seu acesso, pois podem conter dados pessoais.
4. Aplique a skill de [processamento de documentos](.agents/skills/processamento-documentos/SKILL.md) antes da classificação. Ela cria extrações reutilizáveis e atualiza o índice.
5. Produza em `analise/` o índice, a matriz de critérios, o relatório e o formulário necessários, com a mesma proteção de acesso dedicada às evidências.

Não há análise, relatório, formulário nem evidência de um servidor incluídos nesta versão do repositório.

> **Atenção sobre dados pessoais:** Caso faça um fork desse repositório, tenha cuidado de não deixar público nenhum documento com dados pessoais. O autor deste repositório não se responsabiliza por vazamento de dados pessoais de terceiros. A responsabilidade é do usuário que publica o repositório.

## Fluxo de trabalho

1. Adicionar normas em `normas/` e evidências em `documentos_servidor/`.
2. Atualizar o inventário, identificando duplicatas e qualidade/proveniência de cada prova.
3. Extrair os critérios diretamente da norma vigente e relacionar cada documento a um item específico.
4. Calcular a pontuação sem dupla contagem, com referência normativa e ressalvas explícitas.
5. Atualizar relatório, formulário e checklist de protocolo.

Ao incluir novos documentos, revise primeiro o [AGENTS.md](AGENTS.md) e atualize os artefatos de análise afetados. Dados pessoais e documentos comprobatórios devem ser tratados com acesso restrito; não publique este repositório sem a devida revisão e anonimização.

## Licença e uso

Não há licença declarada. Os documentos podem conter dados pessoais e evidências funcionais; use-os exclusivamente para a finalidade administrativa legítima e conforme as regras aplicáveis de proteção de dados.

O autor não se responsabiliza pelo mau uso do sistema, por conclusões adotadas sem validação humana competente ou pela divulgação indevida de informações. O uso de LLMs ou outros serviços de IA está condicionado às políticas de privacidade, retenção e tratamento de dados do serviço escolhido. Antes de enviar documentos a um serviço externo, avalie a necessidade, minimize dados pessoais e verifique sua conformidade com as regras aplicáveis.
