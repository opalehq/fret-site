---
title: O armazém
description: Onde chegam os seus ficheiros, como os envios são arrumados e como os reencontrar.
order: 7
---

O **armazém** são duas coisas:

- no seu disco, a sua **pasta de transferências**, onde cada encomenda é entregue;
- na interface, o ecrã **Armazém**: o **registo** dos envios que chegaram e o **estado** do seu disco.

O cais guarda o que se move, o armazém o que chegou.

## Para onde vão os ficheiros

Cada envio é entregue na pasta escolhida no novo envio (`series/doc`, por exemplo), ou na raiz. Uma ligação de pasta reconstrói a sua própria árvore.

Um ficheiro a ser transferido tem a extensão `.fret`, e recebe o seu nome real na entrega. Um ficheiro que já existe **nunca é substituído**: a encomenda é marcada **Já no armazém** em vez disso.

## Corredores

Um **corredor** é uma pasta do armazém com nome, como **Filmes** para `vídeo/filmes`. Crie os seus em **Definições › Corredores**, com uma ou várias regras:

- **Extensões**: o fim do nome do ficheiro, como `mkv, mp4`;
- **Transportadoras**: de onde vem a encomenda;
- **Palavras no nome**: um texto presente no nome do ficheiro ou do envio.

À partida da sua primeira encomenda, um envio sem pasta vai para o **primeiro** corredor com uma regra correspondente. Basta uma regra, e todo o envio fica junto. Se nenhuma corresponder, vai para a raiz. Uma pasta ou um corredor escolhidos no novo envio têm sempre prioridade, e nada do que já foi entregue é movido.

## Arrumar os envios

Um envio é **arrumado**, ou seja, deixa o cais e vai para o registo, quando **todas** as suas encomendas estão entregues:

- sozinho, após o prazo escolhido em **Definições › Arrumar os envios entregues**: 1 dia por predefinição, de 1 hora a 7 dias, ou **Nunca**;
- de imediato, com **Arrumar 2 envios entregues** no cais, ou **Arrumar no armazém** na página de uma das suas encomendas.

Um envio com uma devolução ao remetente ou uma encomenda danificada fica no cais, para que o veja. Arrumar não muda nada no disco: o envio só muda de ecrã.

## O registo

Os envios arrumados são listados do mais recente para o mais antigo.

- **Procurar no registo**: uma palavra do nome de um envio, de uma encomenda ou de uma ligação, ou um número de encomenda como `FR-0042`.
- **Todas as transportadoras**: mostrar só os envios de uma transportadora.

Clique num envio: aparece a sua etiqueta, com as encomendas e a pasta. Pode então:

| Ação | Efeito |
| --- | --- |
| **Desembalar de novo** | Volta a lançar a desembalagem dos seus arquivos, com uma palavra-passe se for preciso. |
| **Tirar do registo** | O envio sai do registo; os ficheiros ficam no disco. |
| **Eliminar os ficheiros** | Apaga também os seus ficheiros do disco. O Fret pede confirmação. |

### Limpar o registo

O registo guarda tudo, a menos que escolha um prazo em **Definições › Armazém › Esquecer os envios arrumados**: 30 dias, 90 dias ou 1 ano. Os envios mais antigos deixam então o registo sozinhos. Um envio com uma encomenda danificada, uma encomenda de novo em transporte ou uma desembalagem falhada fica. **Os seus ficheiros nunca são eliminados**, mas o Fret deixa de reconhecer as ligações de um envio esquecido.

## O estado do disco

À direita do ecrã, **O teu disco** mostra o espaço usado e o espaço livre, e as pastas mais pesadas do armazém.

## As estatísticas

No topo do ecrã, **Estatísticas** mostra as encomendas entregues nos últimos 30 dias, no último ano ou desde o início, com a sua repartição **Por transportadora** e **Por transitário**. Os números ficam quando um envio deixa o registo, e nunca saem da sua máquina.

<div class="more"><b>Para saber mais</b><p>A documentação técnica (em inglês), para os detalhes e as definições avançadas: <a href="https://opalehq.github.io/fret/use/warehouse/">O armazém</a></p></div>
