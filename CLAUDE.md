# KOLPI — Regras do Projeto

> Agência de serviços de IA para PMEs de delivery (pizzarias, lanchonetes, açaiterias).

## Regras Gerais

1. **Commits automáticos**: toda nova funcionalidade, alteração de regra ou definição deve ser commitada no GitHub com mensagem descritiva em português.
2. **Revisão obrigatória**: todo conteúdo destinado ao cliente (dono do delivery) precisa da aprovação do Wesley antes de ser enviado.
3. **Sem invenção de dados**: nunca inventar informações sobre o negócio do cliente. Se não souber, pesquisar; se não encontrar, não inserir.

## Estrutura do Projeto

```
KOLPI/
├── CLAUDE.md          # Este arquivo — regras e instruções do projeto
├── memoria.md         # Dados do negócio: serviços, preços, tom de pitch, regras
└── (futuras pastas)   # Sites, agentes, automações etc.
```

## Arquivos de Referência

- `memoria.md` — contém serviços, preços, tom do pitch e regras de abordagem da KOLPI.

## Tom de Comunicação

- Próximo e respeitoso, nunca agressivo.
- Foco no problema: perder pedidos por demora no atendimento.
- Mensagens curtas (máx. 120 palavras), sempre terminando com pergunta simples.
- Tom conversacional, nunca extremamente formal.

## Convenções de Código e Commits

- Mensagens de commit em português, no imperativo (ex: "Adicionar página do cardápio").
- Branches para features: `feature/nome-da-feature`.
- Branch principal: `main`.

## Limites deste Arquivo

Este arquivo deve ter no máximo **200 linhas**. Para detalhes específicos, referenciar outros arquivos do projeto.
