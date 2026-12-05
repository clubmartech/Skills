# Skills — suíte de marketing, conteúdo, dados e operação

> 52 skills para agentes de IA, organizadas por finalidade · adaptáveis a qualquer negócio, nicho, mercado e país
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Cada pasta com `SKILL.md` é uma skill autocontida: método em Markdown, `references/` e `scripts/` quando houver.
Nada do texto é de uma empresa específica: marca, oferta, público, mercado, moeda, fuso, lei de privacidade,
ferramentas e identidade visual vêm do **contexto do projeto** e do **`marca.json`** que você preenche.
As mesmas skills existem uma a uma, em repositórios `skill-<nome>`.

## Como usar

1. Instale (seção **Instalação**) e prepare o contexto e o `marca.json` do seu projeto.
2. Abra o agente na raiz do projeto e peça em linguagem natural; cada skill dispara pelos gatilhos da própria
   `description`. Para escolher a skill certa num pedido amplo, use `roteador-de-skills`.
3. Revise o que sai antes de publicar ou executar ações com efeito (publicar, enviar, gastar).

## Exemplo

**Pedido ao agente:**

> Planeja o lançamento do curso de confeitaria em junho: funil, e-mails, posts e os links com UTM.

**O que acontece:** o `roteador-de-skills` divide o pedido e encadeia `funil-isca-digital` (etapas e oferta),
`crm-lifecycle` (régua de e-mails), `carrossel` (posts) e `padrao-de-utm` (links), todas lendo o
`CONTEXTO-DO-PROJETO.md` e o `marca.json`. O exemplo de cada skill está no README do repositório próprio dela.

## Grupos

### Conteúdo editorial — `conteudo-editorial/`

Redação de artigo, verbete e notícia, estilos de copy e material do curso.

| Skill | O que faz | Variáveis | Repositório próprio |
| --- | --- | --- | --- |
| [`redacao-editorial`](conteudo-editorial/redacao-editorial/SKILL.md) | Escrever, pesquisar e preparar artigo, verbete ou notícia no formato editorial do projeto, com fontes verificadas, autoria, HTML limpo, revisão e atualização sem duplicat | `MARCA_CONFIG`, `PROJETO_RAIZ`, `SITE_URL`, `VALIDADOR_CONFIG` | [skill-redacao-editorial](https://github.com/clubmartech/skill-redacao-editorial) |
| [`estilos-de-copywriting`](conteudo-editorial/estilos-de-copywriting/SKILL.md) | Aplica perfis de escrita e persuasão (factual e pesquisado, carta pessoal, curiosidade progressiva, manchete de benefício, razão e demonstração, preocupação existente, ce | — | [skill-estilos-de-copywriting](https://github.com/clubmartech/skill-estilos-de-copywriting) |
| [`noticias-automacao`](conteudo-editorial/noticias-automacao/SKILL.md) | Runbook ponta a ponta de notícias de um site ou blog: temas do dia em fontes oficiais e RSS, checagem de duplicidade, redação no formato notícia (tamanho do projeto, com  | — | [skill-noticias-automacao](https://github.com/clubmartech/skill-noticias-automacao) |
| [`acervo-do-curso`](conteudo-editorial/acervo-do-curso/SKILL.md) | Organiza, consulta, cita e resume o acervo de qualquer curso ou formação (escopo oficial, transcrições por aula, índice, slides, carga horária, personas) a partir dos arq | — | [skill-acervo-do-curso](https://github.com/clubmartech/skill-acervo-do-curso) |

### Design e visual — `design-e-visual/`

Marca, peças de feed, capas, carrosséis, componentes, 3D, Lottie e acervo de mídia.

| Skill | O que faz | Variáveis | Repositório próprio |
| --- | --- | --- | --- |
| [`identidade-de-marca`](design-e-visual/identidade-de-marca/SKILL.md) | Construir e aplicar a identidade de qualquer marca: cores, tipografia, logo, voz, personas, autoria (institucional × pessoal), mascote e regras de uso, com resultado em m | `MARCA_CONFIG`, `PROJETO_RAIZ` | [skill-identidade-de-marca](https://github.com/clubmartech/skill-identidade-de-marca) |
| [`infograficos`](design-e-visual/infograficos/SKILL.md) | Criar infográficos e peças visuais educativas com formato conforme a posição em HTML/CSS exportadas como PNG: arquétipo de layout pelo conteúdo (comparação, matriz, grade | `ATIVOS_DIR`, `CHROME`, `CHROME_PATH`, `ICONES_URL_BASE`, `MARCA_CONFIG`, `PROJETO_RAIZ` | [skill-infograficos](https://github.com/clubmartech/skill-infograficos) |
| [`imagens-de-destaque`](design-e-visual/imagens-de-destaque/SKILL.md) | Gerar imagem de destaque (capa) de artigo, verbete e notícia via CLI de modelo de imagem em três etapas: prompt como metáfora física concreta do conteúdo (nunca ilustraçã | `ACERVO_UA`, `ATIVOS_DIR`, `CAPA_ALTURA`, `CAPA_LARGURA`, `CMS_MCP`, `CMS_SSH_HOST`, `CMS_WP_PATH`, `CODEX_MODELO`, `CODEX_MODELO_RESERVA`, `LOGOS_DIR`, `MARCA_CONFIG`, `PROJETO_RAIZ`, `SITE_URL` | [skill-imagens-de-destaque](https://github.com/clubmartech/skill-imagens-de-destaque) |
| [`componentes-visuais-layout`](design-e-visual/componentes-visuais-layout/SKILL.md) | Adiciona componentes reutilizáveis aos layouts de vídeos e peças estáticas: vidro, estados (antes e depois, progresso, certo e errado), cards, bento, fluxos entre sistema | — | [skill-componentes-visuais-layout](https://github.com/clubmartech/skill-componentes-visuais-layout) |
| [`carrossel`](design-e-visual/carrossel/SKILL.md) | Cria, revisa e organiza carrosséis para Instagram e LinkedIn, escolhendo universo, formato editorial e estilo a partir de referências com páginas internas verificadas; us | — | [skill-carrossel](https://github.com/clubmartech/skill-carrossel) |
| [`carrossel-direcao-visual`](design-e-visual/carrossel-direcao-visual/SKILL.md) | Apoio à skill carrossel para adaptar os estilos visuais salvos: intenção de cena, expressão, perspectiva e relação entre fotografia e texto em páginas de carrossel. Use a | — | [skill-carrossel-direcao-visual](https://github.com/clubmartech/skill-carrossel-direcao-visual) |
| [`carrossel-estruturas`](design-e-visual/carrossel-estruturas/SKILL.md) | Apoio especializado à skill carrossel para escolher entre modelos salvos e planejar a narrativa entre páginas de um carrossel. | — | [skill-carrossel-estruturas](https://github.com/clubmartech/skill-carrossel-estruturas) |
| [`thumbnails-youtube`](design-e-visual/thumbnails-youtube/SKILL.md) | Direciona, gera e confere thumbnails de YouTube como par com o título: escolhe a linha de composição pela promessa do vídeo, define ideia focal, rosto, objeto e texto cur | — | [skill-thumbnails-youtube](https://github.com/clubmartech/skill-thumbnails-youtube) |
| [`threejs-componentes`](design-e-visual/threejs-componentes/SKILL.md) | Desenha e implementa componentes web 3D reutilizáveis com Three.js: hero, cards, cápsulas, materiais de vidro, mapas de sistemas e cenas guiadas por rolagem, com identida | — | [skill-threejs-componentes](https://github.com/clubmartech/skill-threejs-componentes) |
| [`animacao-lottie`](design-e-visual/animacao-lottie/SKILL.md) | Escolher, recolorir, criar, conferir e usar Lottie (.json e .lottie) em vídeo, site e ferramentas: quando Lottie é a mídia certa, curadoria de banco gratuito com licença, | `ATIVOS_DIR`, `MARCA_CONFIG`, `PROJETO_RAIZ` | [skill-animacao-lottie](https://github.com/clubmartech/skill-animacao-lottie) |
| [`acervo-de-midia`](design-e-visual/acervo-de-midia/SKILL.md) | Acha, gera, edita e aprimora imagens, fotos e outras mídias. Busca primeiro no acervo; geração e edição seguem o executor autorizado. Usa bancos públicos com licença e co | `ACERVO_UA`, `ARCHIVE_COLECAO_FILMES`, `ATIVOS_DIR`, `CODEX_MODELO`, `CODEX_MODELO_RESERVA`, `KEYCHAIN_PREFIXO`, `MARCA_CONFIG`, `PASTAS_JSON`, `PEXELS_API_KEY`, `PIXABAY_API_KEY`, `PROJETO_RAIZ` | [skill-acervo-de-midia](https://github.com/clubmartech/skill-acervo-de-midia) |

### Vídeo — `video/`

Produção, roteiro de motion, cortes e ganchos.

| Skill | O que faz | Variáveis | Repositório próprio |
| --- | --- | --- | --- |
| [`producao-de-video`](video/producao-de-video/SKILL.md) | Produzir um vídeo de ponta a ponta, do roteiro ao MP4 conferido: a IA escreve o código que desenha cada quadro (HyperFrames), renderiza no navegador, se confere por mediç | `ACERVO_MIDIA_SCRIPTS`, `ATIVOS_DIR`, `AUDIO_DIR`, `CONTEXTO_PROJETO`, `CORES_POR_MODULO`, `EFEITOS_DIR`, `GLOSSARIO_TRANSCRICAO`, `GRAVACOES_DIR`, `IDIOMA_FALA`, `IGNORAR_PASTAS`, `MARCA_CONFIG`, `MB_POR_MIN`, `OCR_BIN`, `PROJETO_RAIZ`, `SFX_COPIA_LOCAL`, `SFX_FONTES`, `SFX_PACOTE_V2`, `TOM_REF`, `TOM_REF_IMG`, `VIDEO_SCRIPTS`, `WEBCAM_BOX`, `WHISPER_VENV` | [skill-producao-de-video](https://github.com/clubmartech/skill-producao-de-video) |
| [`roteiro-motion-design`](video/roteiro-motion-design/SKILL.md) | Escrever roteiros de animação e motion design minimalista de alto impacto (referência Apple, Vox, tipografia cinética) em tabela de 3 colunas — tempo em blocos de 3 a 5 s | `ATIVOS_DIR`, `CONTEXTO_PROJETO`, `MARCA_CONFIG` | [skill-roteiro-motion-design](https://github.com/clubmartech/skill-roteiro-motion-design) |
| [`cortes-de-video`](video/cortes-de-video/SKILL.md) | Seleciona e prepara cortes de aulas, entrevistas e podcasts longos: transcrição com tempos, trechos autossuficientes, pontuação editorial, reenquadramento por cena, legen | — | [skill-cortes-de-video](https://github.com/clubmartech/skill-cortes-de-video) |
| [`ganchos-de-video`](video/ganchos-de-video/SKILL.md) | Cria roteiros de vídeo orientados a atenção e retenção, combinando ganchos visuais, textuais, verbais, auditivos e narrativos com cenários, cenas filmáveis, storyboard, t | — | [skill-ganchos-de-video](https://github.com/clubmartech/skill-ganchos-de-video) |

### Marketing e vendas — `marketing-e-vendas/`

Funil, CRM, mídia paga, e-mail, SEO/GEO, pesquisa e receita.

| Skill | O que faz | Variáveis | Repositório próprio |
| --- | --- | --- | --- |
| [`funil-isca-digital`](marketing-e-vendas/funil-isca-digital/SKILL.md) | Monta o funil de isca digital de ponta a ponta com portões humanos: escolhe a isca pelo tráfego que já existe, pesquisa com fonte, escreve o material, prepara página de c | — | [skill-funil-isca-digital](https://github.com/clubmartech/skill-funil-isca-digital) |
| [`crm-lifecycle`](marketing-e-vendas/crm-lifecycle/SKILL.md) | CRM, segmentação e ciclo de vida: o que decidir antes da ferramenta (entidade, identificador, estágios, eventos, base legal, dono), modelo mínimo de contato, RFM e sua ve | — | [skill-crm-lifecycle](https://github.com/clubmartech/skill-crm-lifecycle) |
| [`marketing-conversacional`](marketing-e-vendas/marketing-conversacional/SKILL.md) | Marketing conversacional em apps de mensagem (WhatsApp, Messenger, Instagram DM, Telegram, SMS, LINE e outros, conforme o mercado): opt-in, janela de atendimento, templat | — | [skill-marketing-conversacional](https://github.com/clubmartech/skill-marketing-conversacional) |
| [`processo-de-vendas`](marketing-e-vendas/processo-de-vendas/SKILL.md) | Desenhar e operar o processo comercial de infoproduto, educação, serviço ou software: etapas e critérios de passagem, qualificação, proposta e follow-up com prazo, objeçã | — | [skill-processo-de-vendas](https://github.com/clubmartech/skill-processo-de-vendas) |
| [`google-ads-operacao`](marketing-e-vendas/google-ads-operacao/SKILL.md) | Operar Google Ads de Pesquisa e YouTube: escada de lances (Maximizar cliques → conversões → CPA desejado, portões, janela de 15 dias), campanha de fundo de funil com nega | — | [skill-google-ads-operacao](https://github.com/clubmartech/skill-google-ads-operacao) |
| [`arquitetura-de-receita`](marketing-e-vendas/arquitetura-de-receita/SKILL.md) | Checa se portfólio, canais, mecanismos de venda e unit economics formam um sistema — e refaz a conta da campanha com custo de venda, comissão, taxa, refund, inadimplência | — | [skill-arquitetura-de-receita](https://github.com/clubmartech/skill-arquitetura-de-receita) |
| [`pesquisa-de-mercado`](marketing-e-vendas/pesquisa-de-mercado/SKILL.md) | Roteiro de pesquisa de mercado — tamanho, público, concorrência, oportunidades, riscos — que orquestra as skills instaladas em vez de refazê-las, exige fonte e data em ca | — | [skill-pesquisa-de-mercado](https://github.com/clubmartech/skill-pesquisa-de-mercado) |
| [`sintese-de-pesquisa`](marketing-e-vendas/sintese-de-pesquisa/SKILL.md) | Lê um volume grande de material qualitativo de uma vez — entrevistas, transcrições, comentários, mensagens, respostas de formulário, tickets, notas de call — e devolve os | — | [skill-sintese-de-pesquisa](https://github.com/clubmartech/skill-sintese-de-pesquisa) |
| [`email-html`](marketing-e-vendas/email-html/SKILL.md) | Diagramação HTML de e-mail que sobrevive a Gmail, Outlook e Apple Mail: molde único que gera todos os modelos, tabelas e CSS inline, botão em VML, dark mode, preheader, a | `APP_NOME`, `APP_URL`, `ATIVOS_DIR`, `CHATWOOT_URL`, `CONTEXTO_PROJETO`, `EMAIL_SAIDA`, `MARCA_CONFIG`, `PROJETO_RAIZ` | [skill-email-html](https://github.com/clubmartech/skill-email-html) |
| [`seo-e-geo`](marketing-e-vendas/seo-e-geo/SKILL.md) | Visibilidade em busca nas cinco camadas — SEO (ranking), AEO (resposta direta, snippet, PAA, voz), GEO (citado por ChatGPT, Perplexity, Gemini, AI Overviews), AIO (marca  | — | [skill-seo-e-geo](https://github.com/clubmartech/skill-seo-e-geo) |

### Dados e operação — `dados-e-operacao/`

Métricas, UTM, operações de marketing, automações, stack e privacidade.

| Skill | O que faz | Variáveis | Repositório próprio |
| --- | --- | --- | --- |
| [`dados-e-metricas`](dados-e-operacao/dados-e-metricas/SKILL.md) | Dados, métricas e performance: consultar o que já existe (views, queries, painéis) antes de construir de novo, GA4 e GTM, atribuição e por que os números não batem, as qu | — | [skill-dados-e-metricas](https://github.com/clubmartech/skill-dados-e-metricas) |
| [`padrao-de-utm`](dados-e-operacao/padrao-de-utm/SKILL.md) | Padrão único de UTM para toda comunicação que leva tráfego ao site: origem e mídia que o GA4 reconhece (canal previsto antes de publicar), campanha por ação com padrão de | `PROJETO_RAIZ`, `UTM_DOMINIOS_PROPRIOS`, `UTM_REGISTRO` | [skill-padrao-de-utm](https://github.com/clubmartech/skill-padrao-de-utm) |
| [`operacoes-marketing`](dados-e-operacao/operacoes-marketing/SKILL.md) | Operações de marketing: SOP e runbook que são seguidos (dono é papel, passo com resultado observável, "quando dá errado"), definições que travam a operação (lead, MQL, ch | — | [skill-operacoes-marketing](https://github.com/clubmartech/skill-operacoes-marketing) |
| [`automacoes-integracoes`](dados-e-operacao/automacoes-integracoes/SKILL.md) | Integrações e automações: achar template de workflow antes de desenhar do zero, API e webhook, mover dado entre ferramentas, escolher entre iPaaS (n8n, Make, Zapier) e sc | `N8N_API_KEY`, `N8N_API_KEY_FILE`, `N8N_AREAS`, `N8N_BASE`, `N8N_TAXONOMIA_BACKUPS`, `TEMPLATES_DIR` | [skill-automacoes-integracoes](https://github.com/clubmartech/skill-automacoes-integracoes) |
| [`stack-martech`](dados-e-operacao/stack-martech/SKILL.md) | Fundamentos de MarTech: categorias e verticais, arquitetura de stack, escolha e troca de ferramenta na ordem que evita erro (job → o que já existe → categoria → integraçã | `VENDORS_CSV` | [skill-stack-martech](https://github.com/clubmartech/skill-stack-martech) |
| [`governanca-e-privacidade`](dados-e-operacao/governanca-e-privacidade/SKILL.md) | Governança, acesso, risco, qualidade de dados, privacidade por jurisdição (LGPD, GDPR, CCPA/CPRA ou a lei do seu mercado) e uso de imagem: base legal ou aviso para e-mail | — | [skill-governanca-e-privacidade](https://github.com/clubmartech/skill-governanca-e-privacidade) |

### Web e WordPress — `web-e-wordpress/`

Operação do site, plugin MCP, ferramentas HTML e infraestrutura.

| Skill | O que faz | Variáveis | Repositório próprio |
| --- | --- | --- | --- |
| [`site-wordpress`](web-e-wordpress/site-wordpress/SKILL.md) | Operar qualquer site WordPress em produção: as três vias (conector MCP para trabalho interativo, REST para leitura em lote, SSH + wp-cli para mídia e escrita em lote), ti | `CMS_MCP`, `SITE_URL`, `WP_PATH`, `WP_SSH_HOST` | [skill-site-wordpress](https://github.com/clubmartech/skill-site-wordpress) |
| [`plugin-mcp-wordpress`](web-e-wordpress/plugin-mcp-wordpress/SKILL.md) | Manter um plugin WordPress que expõe um servidor MCP: desenhar tool sem inchar o tools/list, o contrato de erro com código estável, superfície pública versus infraestrutu | — | [skill-plugin-mcp-wordpress](https://github.com/clubmartech/skill-plugin-mcp-wordpress) |
| [`ferramentas-html`](web-e-wordpress/ferramentas-html/SKILL.md) | Construir, corrigir, testar e publicar ferramentas web embutidas num CMS (calculadoras, geradores, validadores) como widget HTML com JS e CSS próprios servidos à parte: p | `ASSETS_REMOTE_DIR`, `FERRAMENTAS_PREFIXO`, `FERRAMENTAS_REPO`, `SITE_URL`, `WP_PATH`, `WP_SSH_HOST` | [skill-ferramentas-html](https://github.com/clubmartech/skill-ferramentas-html) |
| [`infra-web`](web-e-wordpress/infra-web/SKILL.md) | Infraestrutura web e de e-mail: DNS e domínio, SPF/DKIM/DMARC e entregabilidade na ordem certa, hospedagem e servidor, CMS e plugins, front-end vs back-end, performance e | `DOMINIO`, `WP_PATH`, `WP_SSH_HOST` | [skill-infra-web](https://github.com/clubmartech/skill-infra-web) |

### Raciocínio e decisão — `raciocinio-e-decisao/`

Pensamento crítico, evidência, restrições e gargalos.

| Skill | O que faz | Variáveis | Repositório próprio |
| --- | --- | --- | --- |
| [`pensamento-critico`](raciocinio-e-decisao/pensamento-critico/SKILL.md) | Lógica, modelos mentais e pensamento crítico para decisão: estruturar o problema, escolher o modelo mental, nomear o viés, separar causa de correlação, análise falsificáv | — | [skill-pensamento-critico](https://github.com/clubmartech/skill-pensamento-critico) |
| [`exigencia-de-evidencia`](raciocinio-e-decisao/exigencia-de-evidencia/SKILL.md) | Recusa aceitar um gargalo enquanto for percepção: pergunta "qual dado sustenta isso?" e devolve a lista exata dos números a levantar (conversão por etapa, margem por prod | — | [skill-exigencia-de-evidencia](https://github.com/clubmartech/skill-exigencia-de-evidencia) |
| [`simplificacao-tecnica`](raciocinio-e-decisao/simplificacao-tecnica/SKILL.md) | Simplifica conteúdo técnico sem falsificá-lo e o transforma em peça com gancho em seis formatos: divisão de tela (antes e depois, mito e fato, expectativa e realidade), e | — | [skill-simplificacao-tecnica](https://github.com/clubmartech/skill-simplificacao-tecnica) |
| [`simulacao-de-consequencia`](raciocinio-e-decisao/simulacao-de-consequencia/SKILL.md) | Roda antes de decisão grande — dobrar aquisição, lançar produto, contratar, cortar custo, mudar preço, trocar plataforma — e projeta o efeito em vendas, entrega, caixa, e | — | [skill-simulacao-de-consequencia](https://github.com/clubmartech/skill-simulacao-de-consequencia) |
| [`triagem-de-restricao`](raciocinio-e-decisao/triagem-de-restricao/SKILL.md) | Pega uma lista de problemas ou hipóteses e separa restrição de melhoria com duas perguntas: isso limita o resultado ou só poderia estar melhor? e, resolvido, o resultado  | — | [skill-triagem-de-restricao](https://github.com/clubmartech/skill-triagem-de-restricao) |
| [`reavaliacao-da-restricao`](raciocinio-e-decisao/reavaliacao-da-restricao/SKILL.md) | Reabre a varredura depois que um gargalo foi resolvido, porque a restrição se desloca: compara hoje com o último diagnóstico, confirma se a restrição anterior saiu, apont | — | [skill-reavaliacao-da-restricao](https://github.com/clubmartech/skill-reavaliacao-da-restricao) |
| [`varredura-de-gargalos`](raciocinio-e-decisao/varredura-de-gargalos/SKILL.md) | Dá zoom out numa operação e devolve hipóteses de gargalo, não um plano, varrendo cinco grupos: mercado e público, arquitetura de receita, gente e gestão, planejamento tri | — | [skill-varredura-de-gargalos](https://github.com/clubmartech/skill-varredura-de-gargalos) |

### Camada de IA — `camada-de-ia/`

Roteamento, criação de skills e agentes, loops, acervo e IA aplicada.

| Skill | O que faz | Variáveis | Repositório próprio |
| --- | --- | --- | --- |
| [`roteador-de-skills`](camada-de-ia/roteador-de-skills/SKILL.md) | Roteador mestre da suíte: dado um tema, disciplina ou pedido amplo, diz qual skill da suíte usar, qual referência abrir, qual skill complementar dá profundidade, em que o | `CONTEXTO_PROJETO` | [skill-roteador-de-skills](https://github.com/clubmartech/skill-roteador-de-skills) |
| [`skills-e-agentes`](camada-de-ia/skills-e-agentes/SKILL.md) | Criar, adaptar, instalar, verificar e replicar skills e agentes: fonte de verdade única, instalador que replica em cada runtime, verificador de saúde, catálogo medido, re | — | [skill-skills-e-agentes](https://github.com/clubmartech/skill-skills-e-agentes) |
| [`engenharia-de-loop`](camada-de-ia/engenharia-de-loop/SKILL.md) | Desenha, registra, roda e audita loops de agente — trabalho que se repete sem alguém pedir (/loop, agendamento, hook, lote): portão, estado lido antes de agir, plano com  | — | [skill-engenharia-de-loop](https://github.com/clubmartech/skill-engenharia-de-loop) |
| [`negocio-loop`](camada-de-ia/negocio-loop/SKILL.md) | Protocolo do loop que aprende sobre o negócio sem virar diário: releia o trabalho (não a conversa), separe em quatro baldes, aplique três testes (durável, não-derivável,  | — | [skill-negocio-loop](https://github.com/clubmartech/skill-negocio-loop) |
| [`organizacao-do-acervo`](camada-de-ia/organizacao-do-acervo/SKILL.md) | Navegar e organizar um acervo compartilhado (drive, repositório de documentos, pasta de projeto): onde cada tipo de arquivo vive, onde entra um arquivo novo, índice raiz  | `NOMES_EXCECOES`, `NOMES_LIMITE`, `NOMES_PROTEGIDAS`, `PROJETO_RAIZ` | [skill-organizacao-do-acervo](https://github.com/clubmartech/skill-organizacao-do-acervo) |
| [`ia-aplicada`](camada-de-ia/ia-aplicada/SKILL.md) | IA aplicada à operação: escolher abordagem (prompt, prompt + acervo, RAG, fine-tuning, agente ou nada de IA), avaliar saída com casos reais e critério binário, guardrails | — | [skill-ia-aplicada](https://github.com/clubmartech/skill-ia-aplicada) |

## Instalação

```bash
gh repo clone clubmartech/Skills
cd Skills
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Só uma parte:

```bash
./instalar.sh claude --grupo video            # um grupo
./instalar.sh claude --skill padrao-de-utm   # uma skill
```

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Com `--projeto`, o instalador também cria no projeto o `CONTEXTO-DO-PROJETO.md` (a partir do modelo) e o
`marca.json` (a partir do exemplo), **só se ainda não existirem**. Preencha os dois com os dados do seu negócio.

Em terminal interativo, o `instalar.sh` pergunta cada variável do `.env.example` e grava em
`~/.config/skills/skills.env` (permissão 600); as chaves de API que os scripts sabem ler do Keychain do macOS
podem ir para lá. Para carregar as variáveis em todo terminal:

```bash
echo '[ -f "$HOME/.config/skills/skills.env" ] && source "$HOME/.config/skills/skills.env"' >> ~/.zshrc
```

Prefere à mão? `cp .env.example .env`, preencha e rode `set -a; source .env; set +a` antes dos scripts.

Depois, abra uma sessão nova do agente.

## Configuração em 3 passos

1. **Contexto do projeto** — copie `CONTEXTO-DO-PROJETO.modelo.md` para a raiz do seu projeto como
   `CONTEXTO-DO-PROJETO.md` e preencha o que souber (o `instalar.sh --projeto` faz a cópia). Campo vazio não
   quebra nada: o agente pergunta quando precisar.
2. **Marca** — copie `marca.exemplo.json` para `marca.json` e troque nome, cores, fontes e logo. Sem ele, as
   peças saem com uma paleta neutra.
3. **Variáveis** — só 63 variáveis existem e 35 das 52 skills não pedem nenhuma.

| Variável | Obrigatória | Segredo | Para que serve | Como preencher |
| --- | --- | --- | --- | --- |
| `ACERVO_MIDIA_SCRIPTS` | não | não | pasta scripts/ da skill acervo-de-midia (trilha_sintetizada.py) | padrão: pasta irmã desta skill Ex.: `../acervo-de-midia/scripts`. |
| `ACERVO_UA` | não | não | User-Agent do baixar_logo.py | padrão neutro |
| `APP_NOME` | não | não | só apps.py: nome do app nos textos | padrão 'sua conta' Ex.: `Área do cliente`. |
| `APP_URL` | sim | não | só apps.py: endereço do app que envia e-mails de acesso | export APP_URL=...; sem padrão Ex.: `https://app.exemplo.com`. |
| `ARCHIVE_COLECAO_FILMES` | não | não | Coleção do Archive.org para a fonte filmes-arquivo (opcional) | Deixe vazio para buscar qualquer filme em domínio público; para uma coleção, copie o identificador da URL archive.org/details/<identificador>. |
| `ASSETS_REMOTE_DIR` | não | não | pasta de assets no servidor | publicar Ex.: `wp-content/uploads/ferramentas/`. |
| `ATIVOS_DIR` | não | não | Pasta de ativos (imagens, vídeos, sons, logos). | padrão $PROJETO_RAIZ/ativos; trilha em $ATIVOS_DIR/audio/ Ex.: `ativos/`. |
| `AUDIO_DIR` | não | não | pasta de áudio com SFX Padrão/ e SFX Sintetizados/ | padrão $ATIVOS_DIR/audio |
| `CAPA_ALTURA` | não | não | dimensão do acervo de capas | padrão 1536x1024 (gerar_lote.py e conferir_capas.py) Ex.: `1536 / 1024`. |
| `CAPA_LARGURA` | não | não | dimensão do acervo de capas | padrão 1536x1024 (gerar_lote.py e conferir_capas.py) Ex.: `1536 / 1024`. |
| `CHATWOOT_URL` | sim | não | só chatwoot.py: endereço da instalação do Chatwoot | export CHATWOOT_URL=...; sem padrão Ex.: `https://atendimento.exemplo.com`. |
| `CHROME` | não | não | Executável do Chrome/Chromium (CHROME_PATH também aceito) | autodetecta caminhos comuns Ex.: `/usr/bin/google-chrome`. |
| `CHROME_PATH` | não | não | Lida pelos scripts da skill. |  |
| `CMS_MCP` | não | não | nome/prefixo do conector MCP | sem padrão; sem ele usa REST+wp-cli Ex.: `meusite-wp`. |
| `CMS_SSH_HOST` | não | não | alias SSH do servidor do CMS | obrigatório só para upload por wp-cli (documentado, sem script) Ex.: `meu-servidor`. |
| `CMS_WP_PATH` | não | não | pasta do WordPress no servidor | idem Ex.: `domains/exemplo.com/public_html`. |
| `CODEX_MODELO` | não | não | modelo e reserva do Codex | trocar pelos que a conta aceita Ex.: `gpt-5.6-luna`. |
| `CODEX_MODELO_RESERVA` | não | não | modelo e reserva do Codex | trocar pelos que a conta aceita Ex.: `gpt-5.6-luna`. |
| `CONTEXTO_PROJETO` | não | não | Caminho do arquivo de contexto do projeto. | padrão $PROJETO_RAIZ/CONTEXTO-DO-PROJETO.md |
| `CORES_POR_MODULO` | não | não | JSON opcional de cor por módulo e por sigla (aulas em série) | Ex.: `$ATIVOS_DIR/cores-por-modulo.json`. |
| `DOMINIO` | sim | não | domínio dos comandos de DNS | sem padrão Ex.: `exemplo.com`. |
| `EFEITOS_DIR` | não | não | biblioteca de efeitos (Aprovados/ e Em avaliação/) | padrão $ATIVOS_DIR/efeitos |
| `EMAIL_SAIDA` | não | não | pasta onde modelos e galeria são gravados | padrão $PROJETO_RAIZ/emails; gerar_modelos.py aceita argumento Ex.: `/caminho/emails`. |
| `FERRAMENTAS_PREFIXO` | sim | não | prefixo curto de arquivos, classe e runtime | padrão sugerido ft Ex.: `ex`. |
| `FERRAMENTAS_REPO` | sim | não | raiz do repositório das ferramentas | sem padrão Ex.: `~/projetos/ferramentas-html`. |
| `GLOSSARIO_TRANSCRICAO` | não | não | JSON de nomes/marcas/termos que a transcrição erra e de cacoetes de fala do idioma | Ex.: `$ATIVOS_DIR/glossario-transcricao.json`. |
| `GRAVACOES_DIR` | não | não | pasta das gravações brutas | padrão $ATIVOS_DIR/gravacoes |
| `ICONES_URL_BASE` | não | não | Lida pelos scripts da skill. |  |
| `IDIOMA_FALA` | não | não | idioma falado na transcrição | padrão pt |
| `IGNORAR_PASTAS` | não | não | pastas ignoradas ao procurar gravações (gerar_configs.py) | Ex.: `Antigos,old`. |
| `KEYCHAIN_PREFIXO` | não | não | Prefixo dos itens de segredo no Keychain do macOS. | itens <prefixo>-pexels-api-key e -pixabay-api-key Ex.: `skills`. |
| `LOGOS_DIR` | não | não | pasta de logos de terceiros | padrão $ATIVOS_DIR/midia/logos-de-ferramentas Ex.: `./ativos/midia/logos-de-ferramentas`. |
| `MARCA_CONFIG` | não | não | Caminho do `marca.json` (paleta, fontes, logo). | padrão $PROJETO_RAIZ/marca.json; sem ele, paleta neutra e aviso |
| `MB_POR_MIN` | não | não | MB por minuto médio da gravação (detectar_partes.py) | Ex.: `4.53`. |
| `N8N_API_KEY` | sim | sim | chave da API | ou N8N_API_KEY_FILE |
| `N8N_API_KEY_FILE` | não | não | arquivo com a chave | alternativa Ex.: `~/.n8n-key`. |
| `N8N_AREAS` | não | não | JSON das áreas do padrão de nomes | padrão embutido Ex.: `{"ATD":"atendimento"}`. |
| `N8N_BASE` | sim | não | URL da API do n8n | sem padrão; erro claro se faltar Ex.: `https://n8n.exemplo.com/api/v1`. |
| `N8N_TAXONOMIA_BACKUPS` | não | não | pasta de backups | padrão relativo Ex.: `./n8n-taxonomia-backups`. |
| `NOMES_EXCECOES` | não | não | arquivos nunca renomeados | soma-se à lista embutida Ex.: `MEU.md`. |
| `NOMES_LIMITE` | não | não | limite de caracteres do nome | padrão 80 |
| `NOMES_PROTEGIDAS` | não | não | pastas que marcam árvore onde renomear quebra referência | padrão _catalogo,.claude,.agents,.codex |
| `OCR_BIN` | não | não | binário de OCR compilado de ocr.swift (macOS/Vision) | Ex.: `~/.local/share/video-skills/ocr`. |
| `PASTAS_JSON` | não | não | cópia própria do pastas.json | padrão references/pastas.json Ex.: `./pastas.json`. |
| `PEXELS_API_KEY` | não | sim | chave Pexels | pexels.com/api No macOS também pode ficar no Keychain, item `<KEYCHAIN_PREFIXO>-pexels-api-key`. |
| `PIXABAY_API_KEY` | não | sim | chave Pixabay | pixabay.com/api/docs No macOS também pode ficar no Keychain, item `<KEYCHAIN_PREFIXO>-pixabay-api-key`. |
| `PROJETO_RAIZ` | não | não | Raiz do seu projeto. | padrão: diretório atual Ex.: `~/meu-projeto`. |
| `SFX_COPIA_LOCAL` | não | não | cópia local (fora da nuvem) do SFX Padrão | Ex.: `~/sfx-local`. |
| `SFX_FONTES` | não | não | pacotes de som baixados | padrão $ATIVOS_DIR/sfx-fontes |
| `SFX_PACOTE_V2` | não | não | pacote externo do estilo de som aula-v2 | Ex.: `$SFX_FONTES/pacote-v2`. |
| `SITE_URL` | sim | não | URL canônica do site | sem padrão Ex.: `https://exemplo.com`. |
| `TEMPLATES_DIR` | não | não | pasta de templates de workflow | busca de templates Ex.: `~/templates-workflow`. |
| `TOM_REF` | não | não | R,G,B,C da referência de tom (equalizar_tom.py) | Ex.: `165.2,110.7,97.6,44.2`. |
| `TOM_REF_IMG` | não | não | quadro de referência do tom de pele (recorte do rosto, PNG) | Ex.: `$ATIVOS_DIR/tom-de-pele/referencia.png`. |
| `UTM_DOMINIOS_PROPRIOS` | não | não | domínios próprios, separados por vírgula (links para eles não levam UTM) | padrão: lista em references/combinacoes.json (exemplo.com) Ex.: `exemplo.com,blog.exemplo.com`. |
| `UTM_REGISTRO` | não | não | CSV do registro de campanhas | padrão $PROJETO_RAIZ/registro-de-campanhas.csv Ex.: `~/meu-projeto/registro-de-campanhas.csv`. |
| `VALIDADOR_CONFIG` | não | não | caminho do JSON de regras do validador | padrão $PROJETO_RAIZ/validador-editorial.json; sem arquivo, regras neutras |
| `VENDORS_CSV` | não | não | CSV da base de fornecedores (exemplo no script de consulta do contexto) | só se o projeto tiver base própria Ex.: `dados/vendors.csv`. |
| `VIDEO_SCRIPTS` | não | não | pasta scripts/ desta skill quando o mixer roda copiado | Ex.: `./scripts`. |
| `WEBCAM_BOX` | não | não | x,y,w,h da câmera dentro da gravação | Ex.: `1552,325,325,432`. |
| `WHISPER_VENV` | não | não | ambiente Python com faster-whisper | Ex.: `~/.local/share/video-skills/venv-whisper`. |
| `WP_PATH` | não | não | pasta do WordPress no servidor | só para wp-cli Ex.: `~/public_html`. |
| `WP_SSH_HOST` | não | não | alias SSH do servidor | só para wp-cli Ex.: `meusite-prod`. |

Quem usa cada variável:

- `ACERVO_MIDIA_SCRIPTS`: `producao-de-video`
- `ACERVO_UA`: `acervo-de-midia`, `imagens-de-destaque`
- `APP_NOME`: `email-html`
- `APP_URL`: `email-html`
- `ARCHIVE_COLECAO_FILMES`: `acervo-de-midia`
- `ASSETS_REMOTE_DIR`: `ferramentas-html`
- `ATIVOS_DIR`: `acervo-de-midia`, `animacao-lottie`, `email-html`, `imagens-de-destaque`, `infograficos`, `producao-de-video`, `roteiro-motion-design`
- `AUDIO_DIR`: `producao-de-video`
- `CAPA_ALTURA`: `imagens-de-destaque`
- `CAPA_LARGURA`: `imagens-de-destaque`
- `CHATWOOT_URL`: `email-html`
- `CHROME`: `infograficos`
- `CHROME_PATH`: `infograficos`
- `CMS_MCP`: `imagens-de-destaque`, `site-wordpress`
- `CMS_SSH_HOST`: `imagens-de-destaque`
- `CMS_WP_PATH`: `imagens-de-destaque`
- `CODEX_MODELO`: `acervo-de-midia`, `imagens-de-destaque`
- `CODEX_MODELO_RESERVA`: `acervo-de-midia`, `imagens-de-destaque`
- `CONTEXTO_PROJETO`: `email-html`, `producao-de-video`, `roteador-de-skills`, `roteiro-motion-design`
- `CORES_POR_MODULO`: `producao-de-video`
- `DOMINIO`: `infra-web`
- `EFEITOS_DIR`: `producao-de-video`
- `EMAIL_SAIDA`: `email-html`
- `FERRAMENTAS_PREFIXO`: `ferramentas-html`
- `FERRAMENTAS_REPO`: `ferramentas-html`
- `GLOSSARIO_TRANSCRICAO`: `producao-de-video`
- `GRAVACOES_DIR`: `producao-de-video`
- `ICONES_URL_BASE`: `infograficos`
- `IDIOMA_FALA`: `producao-de-video`
- `IGNORAR_PASTAS`: `producao-de-video`
- `KEYCHAIN_PREFIXO`: `acervo-de-midia`
- `LOGOS_DIR`: `imagens-de-destaque`
- `MARCA_CONFIG`: `acervo-de-midia`, `animacao-lottie`, `email-html`, `identidade-de-marca`, `imagens-de-destaque`, `infograficos`, `producao-de-video`, `redacao-editorial`, `roteiro-motion-design`
- `MB_POR_MIN`: `producao-de-video`
- `N8N_API_KEY`: `automacoes-integracoes`
- `N8N_API_KEY_FILE`: `automacoes-integracoes`
- `N8N_AREAS`: `automacoes-integracoes`
- `N8N_BASE`: `automacoes-integracoes`
- `N8N_TAXONOMIA_BACKUPS`: `automacoes-integracoes`
- `NOMES_EXCECOES`: `organizacao-do-acervo`
- `NOMES_LIMITE`: `organizacao-do-acervo`
- `NOMES_PROTEGIDAS`: `organizacao-do-acervo`
- `OCR_BIN`: `producao-de-video`
- `PASTAS_JSON`: `acervo-de-midia`
- `PEXELS_API_KEY`: `acervo-de-midia`
- `PIXABAY_API_KEY`: `acervo-de-midia`
- `PROJETO_RAIZ`: `acervo-de-midia`, `animacao-lottie`, `email-html`, `identidade-de-marca`, `imagens-de-destaque`, `infograficos`, `organizacao-do-acervo`, `padrao-de-utm`, `producao-de-video`, `redacao-editorial`
- `SFX_COPIA_LOCAL`: `producao-de-video`
- `SFX_FONTES`: `producao-de-video`
- `SFX_PACOTE_V2`: `producao-de-video`
- `SITE_URL`: `ferramentas-html`, `imagens-de-destaque`, `redacao-editorial`, `site-wordpress`
- `TEMPLATES_DIR`: `automacoes-integracoes`
- `TOM_REF`: `producao-de-video`
- `TOM_REF_IMG`: `producao-de-video`
- `UTM_DOMINIOS_PROPRIOS`: `padrao-de-utm`
- `UTM_REGISTRO`: `padrao-de-utm`
- `VALIDADOR_CONFIG`: `redacao-editorial`
- `VENDORS_CSV`: `stack-martech`
- `VIDEO_SCRIPTS`: `producao-de-video`
- `WEBCAM_BOX`: `producao-de-video`
- `WHISPER_VENV`: `producao-de-video`
- `WP_PATH`: `ferramentas-html`, `infra-web`, `site-wordpress`
- `WP_SSH_HOST`: `ferramentas-html`, `infra-web`, `site-wordpress`

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
