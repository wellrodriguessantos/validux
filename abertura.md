# VALIDUX · Abertura: banco de perguntas-chave e storytelling (referência)

Complementa o §4.0 do SKILL.md. Leia primeiro o que já existe (pedido, PRD, caderno, Figma) e pergunte só o que falta, num bloco agrupado. Em voz, uma pergunta por vez. Com * o mínimo para começar.

## 1. O que é real e o que é marcação *

Pergunte por tela ou por seção. Para cada tipo de conteúdo, marque **final**, **provisório** ou **marcação (placeholder)**.

| Conteúdo | Pergunta |
|---|---|
| Texto | Os títulos, botões, mensagens de erro e textos legais são finais ou lorem/rascunho? |
| Imagem e ilustração | As imagens são as reais do produto, de banco provisório ou só ilustram o espaço? |
| Número e valor | Preços, taxas, saldos, prazos e porcentagens são reais, exemplo realista ou aleatórios? |
| Vídeo e animação | Existe vídeo ou motion previsto? Está representado por um quadro parado? |
| Ícone | Os ícones são do design system ou temporários? |
| Dado de pessoa | Nomes, CPFs, endereços e fotos de perfil são fictícios? (nunca traga dado real de cliente) |
| Componente | Há componente desanexado, provisório ou que ainda vai virar variante? |

E também:
- Quais telas, frames ou camadas são ilustrativos e **não** devem ser avaliados? (marcações, anotações, numerações, setas de fluxo, rascunhos, versões antigas, explorações descartadas)
- Alguma funcionalidade aparece na tela mas está fora do escopo desta entrega?
- Existem estados que ainda não foram desenhados e que eu não devo cobrar agora?

Regra: conteúdo de marcação não vira achado de conteúdo. Se a marcação esconder algo que muda a tarefa (um valor que define a decisão, um texto legal obrigatório), vira pergunta.

## 2. Produto e tarefa *

- Que problema este produto ou esta funcionalidade resolve?
- Qual a tarefa principal que a pessoa precisa concluir nesta tela? E a secundária?
- De onde a pessoa chega (ponto de entrada) e para onde vai depois?
- Qual o caminho feliz? Quais os caminhos de erro e exceção mais prováveis?
- O que acontece se ela desistir no meio?

## 3. Público *

- Quem é a pessoa? Há segmentos com necessidades diferentes?
- Em que contexto usa (pressa, rua, uma mão, conexão ruim, horário)?
- Qual a familiaridade com o produto e com o tema (novato, recorrente, especialista)?
- Que necessidades de acessibilidade são esperadas nesse público?
- Como ela resolve isso hoje, sem esta tela? O que usa no lugar?
- Existe persona, proto-persona ou pesquisa de público? É baseada em dado ou suposição?

## 4. Regras do produto *

- Regras de negócio e elegibilidade (quem pode, quando, quanto)?
- Limites, valores mínimos e máximos, prazos, tarifas?
- Itens obrigatórios por lei, regulador, Jurídico ou Compliance?
- Dependências de outros times, sistemas ou parceiros?

## 5. Dados e relatórios

Peça sempre, com o ganho: "Com dados do produto, os achados deixam de ser opinião e o mapa de calor passa a valer."

| Dado | Formato aceito | O que destrava |
|---|---|---|
| Analytics (funil, abandono, cliques, tempo) | Print, Excel, CSV, tabela | Achados medidos; mapa de dados |
| Mapa de calor ou gravação real (Hotjar, Clarity) | Print, export, link | Cruzamento direto com heurísticas e vieses |
| Teste (usabilidade, first-click, 5 segundos) | Planilha, notas, fotos de post-it | Achados observados; severidade calibrada |
| Voz do cliente (tickets, avaliações, NPS, chat) | Print, planilha, texto | Confirma ou derruba hipóteses |
| Benchmark ou concorrente | Print com data | Contraponto com fato observável |
| Pesquisa de mercado ou relatório interno | PDF, slide, link | Contexto de negócio e público |
| Fotos de uso real, campo | Foto | Contexto adverso |
| Decisões já tomadas | Texto, ata, caderno | Não reabrir sem dado novo |

Pergunte também: de que período é o dado, qual a amostra, quem ficou de fora (quem desistiu antes não aparece).

## 6. Parâmetros da análise (para ir mais fundo)

- **Critério de sucesso combinado antes:** o que precisa ser verdade para esta tela passar?
- **Métrica principal e guardrail:** o que deve subir e o que não pode piorar?
- **Portão:** G0 enquadramento, G1 conceito, G2 critique, G3 handoff ou G4 design QA?
- **Lentes:** só o núcleo ou também acessibilidade completa, conteúdo, ética, design system, negócio?
- **Profundidade:** rápida (5 achados), padrão ou profunda (fluxo inteiro, todos os estados)?
- **Severidade aceitável:** o que bloqueia o lançamento para este time?
- **Restrições:** prazo, tecnologia, marca, o que não pode mudar?
- **Entrega:** chat, relatório, cartas de viés, mapa de calor, Figma em cópia?
- **Quem decide** com base nesta validação?

## 7. Aposta do designer

"Acredito que ___ porque ___. Estaria errado se ___."

Se o designer não souber o "estaria errado se", ajude: "Que resultado de teste faria você mudar esta tela?"

## 8. Storytelling do produto

Monte com as respostas e mostre para o designer confirmar ou corrigir antes de avaliar.

```
Para <público>, que <situação e dor>,
<produto> ajuda a <job> nesta tela, ao <ação principal>.
Hoje resolve com <alternativa>; o diferencial é <valor>.
Sucesso é <critério e métrica>, sem piorar <guardrail>.
Regras que não quebram: <regras>.
Real: <final> · Marcação, fora da análise: <ignorar>.
Aposta: <aposta> · Errado se: <refutação>.
Lacunas: <o que não se sabe e como limita o parecer>.
```

Como usar a história:
- Cada achado, viés e sinal do product builder se liga a uma linha dela.
- Linha vazia é lacuna: vira pergunta ou provocação, nunca suposição.
- Se a história não fecha (público vago, sem alternativa, sem critério), isso já é o primeiro achado: o problema está antes da tela.
- Salve no caderno do produto e reaproveite nas próximas telas, perguntando só o que mudou.

## 9. Exemplo de abertura (bloco único)

```
Antes de avaliar, preciso fechar a história do produto com você:

1. Real ou marcação: nesta tela, textos, imagens, valores e vídeo são finais? O que é só ilustrativo e devo ignorar?
2. Tarefa: o que a pessoa precisa concluir aqui?
3. Público: quem é, em que contexto usa e como resolve isso hoje?
4. Regras: limites, valores, prazos ou obrigatórios que não podem quebrar?
5. Dados: tem analytics, teste, tickets, benchmark ou relatório? Pode mandar print, Excel ou foto.
6. Parâmetros: o que precisa ser verdade para passar? Qual métrica e qual guardrail? Rápida, padrão ou profunda?
7. Sua aposta: acredito que ___ porque ___; estaria errado se ___.
```
