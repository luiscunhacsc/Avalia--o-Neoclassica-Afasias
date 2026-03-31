# Painel de Decisão Guiada para Afasias (Neoclássico)

Aplicação web estática standalone para treino da classificação neoclássica das afasias.
Toda a interface, estilos e lógica estão embebidos em `index.html` (ficheiro único).

## Objetivo

A aplicação ajuda a estudar o raciocínio diagnóstico com três zonas visuais:

- `Checklist de sintomas` (coluna esquerda)
- `Tipos de afasia com % de compatibilidade` (coluna central)
- `Diagnóstico sugerido, justificação e razão de exclusão` (coluna direita)

## Estrutura do projeto

```text
.
├── index.html
└── README.md
```

## Como executar

1. Faça download/clone do repositório.
2. Abra `index.html` no browser.

Opcional (servidor local):

```bash
python -m http.server 8000
```

Depois abra `http://localhost:8000`.

## Como usar

1. Na coluna esquerda, selecione os sintomas observados.
2. Veja a atualização automática dos cards de compatibilidade no centro.
3. Leia na coluna direita:
- diagnóstico sugerido
- justificação baseada em correspondências
- razões de exclusão para alternativas próximas
4. Clique em **Mostrar diagnóstico definitivo** para ver a regra aplicada (tríade principal + critérios de suporte).
5. Use **Ver em ecrã inteiro** para alternar entre vista normal e fullscreen.
6. Use **Sair** para encerrar rapidamente; se o browser bloquear o fecho automático, surge uma instrução para fechar o separador/janela.

## Mini-guia: como estudar o modelo

1. Comece pela tríade clássica: `fluência`, `compreensão`, `repetição`.
2. Use `nomeação`, `parafasias`, `esforço articulatório` e `ecolalia` para desempate.
3. Compare tipos vizinhos:
- Broca vs Transcortical Motora (diferença principal: repetição)
- Wernicke vs Transcortical Sensitiva (diferença principal: repetição)
- Condução vs Anómica (diferença principal: repetição + parafasia fonémica)
4. Revele o diagnóstico definitivo apenas depois de formular uma hipótese.
5. Repita com perfis diferentes para consolidar padrões.

## Arquitetura e funções principais

O motor está no bloco `<script>` dentro de `index.html` com funções explícitas:

- `buildChecklist()`
- `scoreAfasia(values)`
- `buildCards(scores)`
- `buildResult(scores)`

Mais componentes de suporte:

- `resolveDefinitive(scores, values)` para regra final
- `render()` para atualização da interface
- `resetChecklist()` para recomeçar um caso

## Acessibilidade e UX

- Navegação por teclado (`tab`, setas em radio groups)
- Labels e fieldsets semânticos
- `aria-live` para atualização do resultado
- Contraste alto e foco visível
- Interface responsiva (desktop, tablet, mobile)
- Ajustes específicos para boa legibilidade em FHD (1080p) e QHD (1440p)
- Ajuste dedicado para ecrãs ultrawide (ex.: 3440x1440)

## Referências

Modelo neoclássico (base Wernicke-Lichtheim-Geschwind):

- Lichtheim, L. (1885). *On Aphasia*. Brain, 7(4), 433-484. DOI: https://doi.org/10.1093/brain/7.4.433 (registo com acesso ao PDF: https://www.mpi.nl/publications/item2354888/aphasia)
- Geschwind, N. (1965). *Disconnexion syndromes in animals and man. I*. Brain, 88(2), 237-294. DOI: https://doi.org/10.1093/brain/88.2.237 | PubMed: https://pubmed.ncbi.nlm.nih.gov/5318481/
- Geschwind, N. (1965). *Disconnexion syndromes in animals and man. II*. Brain, 88(3), 585-644. DOI: https://doi.org/10.1093/brain/88.3.585 | PubMed: https://pubmed.ncbi.nlm.nih.gov/5318824/
- Weems, S. A., & Reggia, J. A. (2006). *Simulating single word processing in the classic aphasia syndromes based on the Wernicke-Lichtheim-Geschwind theory*. Brain and Language, 98(3), 291-309. DOI: https://doi.org/10.1016/j.bandl.2006.06.001 | PubMed: https://pubmed.ncbi.nlm.nih.gov/16828860/
- Bernal, B., & Ardila, A. (2009). *The arcuate fasciculus and the disconnection theme in language and aphasia: History and current state*. Cortex, 45(8), 953-961. DOI: https://doi.org/10.1016/j.cortex.2008.04.011 | PMC: https://pmc.ncbi.nlm.nih.gov/articles/PMC2740371/

Modelo de Dupla Via (processamento da linguagem escrita):

- Coltheart, M., Rastle, K., Perry, C., Langdon, R., & Ziegler, J. C. (2001). *DRC: a dual route cascaded model of visual word recognition and reading aloud*. Psychological Review, 108(1), 204-256. DOI: https://doi.org/10.1037/0033-295X.108.1.204 | PubMed: https://pubmed.ncbi.nlm.nih.gov/11212628/
- Perry, C., Ziegler, J. C., & Zorzi, M. (2007). *Nested incremental modeling in the development of computational theories: The CDP+ model of reading aloud*. Psychological Review, 114(2), 273-315. DOI: https://doi.org/10.1037/0033-295X.114.2.273 | PubMed: https://pubmed.ncbi.nlm.nih.gov/17500628/

Para aprofundar mais: Modelo Neurocognitivo de Processamento da Linguagem (Modelo de Dupla Via): https://luiscunhacsc.github.io/Modelo-de-Dupla-Via-Neuropsicologia/

## Nota

Ferramenta para ensino e treino. Não substitui avaliação neuropsicológica formal nem decisão clínica isolada.
