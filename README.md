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

## Referências

Classificação neoclássica e síndromes clássicas:

- StatPearls (Aphasia overview): https://www.ncbi.nlm.nih.gov/books/NBK559315/
- Goodglass, Kaplan & Barresi (BDAE-3, referência clínica clássica): https://www.proedinc.com/Products/12540/boston-diagnostic-aphasia-examinationthird-edition-bdae3.aspx

Modelo de dupla via (Coltheart):

- Coltheart, Rastle, Perry, Langdon, & Ziegler (2001). DRC model. https://doi.org/10.1037/0033-295X.108.1.204

## Nota

Ferramenta para ensino e treino. Não substitui avaliação neuropsicológica formal nem decisão clínica isolada.
