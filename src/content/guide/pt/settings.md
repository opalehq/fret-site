---
title: Definições
description: Todas as definições do Fret em palavras simples. Tudo se aplica sem reiniciar.
order: 9
---

Abra as definições com a roda dentada, no canto superior direito. Tudo o que mudar aplica-se **sem reiniciar o Fret**. Se uma secção tiver um botão para guardar, clique nele.

## Gabarito

O **gabarito** é a velocidade máxima de todo o cais, repartida entre as transferências. Escolha um valor proposto, **Sem limite**, ou **outro** para escrever o seu. As transferências em curso abrandam ou aceleram de imediato.

> **Bom saber** Para deixar espaço na sua ligação, escolha um gabarito um pouco abaixo da sua largura de banda. O [horário do cais](/pt/guide/dock) também o pode baixar só a certas horas.

## Portas do cais

- **Portas do cais**: quantas encomendas viajam ao mesmo tempo, de 1 a 12. Predefinição: 3.
- **Segmentos por encomenda**: em quantos pedaços um ficheiro grande é transferido ao mesmo tempo, de 1 a 16. Predefinição: 4. Alguns serviços aceitam menos: o Fret continua com as ligações que eles aceitam.
- **Cais aberto**: desativado, nada parte, e as encomendas em trânsito voltam ao cais mantendo o que receberam.
- **Torrents confiados ao**: o seu transitário ou o seu cliente de torrents, quando ambos estão ligados. Cada envio pode escolher outro. Ver [Torrents e usenet](/pt/guide/torrents-usenet).

## Horário do cais

Faixas semanais para fechar o cais, limitar o gabarito ou abrir a faixa dos envios **Noturno**. Ver [Acompanhar as encomendas no cais](/pt/guide/dock).

## Arrumar os envios entregues

Quanto tempo um envio totalmente entregue fica no cais antes de passar para o [armazém](/pt/guide/warehouse): 1 hora, 6 horas, 1 dia (predefinição), 3 dias, 7 dias, ou **Nunca**.

**Esquecer os envios arrumados**: após 30 dias, 90 dias, 1 ano, ou **Nunca** (predefinição). Só o [registo](/pt/guide/warehouse) é limpo, os seus ficheiros ficam.

## Corredores

Pastas com nome cujas regras arrumam os envios. A ordem conta: ganha o primeiro corredor que corresponder. Ver [O armazém](/pt/guide/warehouse#corredores). Depois, clique em **Guardar os corredores**.

## Recolha e desembalagem

- **Recolha (Click'n'Load)**: receber as ligações de sites e extensões. Ver [Enviar a partir do navegador](/pt/guide/browser).
- **Confirmar os envios recolhidos**: os envios recolhidos esperam pela sua aprovação no cais. Ativado por predefinição, e é melhor deixar assim.
- **Desembalagem automática** e **Deitar fora as caixas**: ver [Desembalagem](/pt/guide/unpacking).
- **Palavras-passe guardadas**: uma por linha, tentadas depois da do envio.

## Notificações

Uma mensagem por envio, quando já nada se mexe nele, desembalagem incluída: entregue, ou quantas encomendas falharam. Uma encomenda que retém não é uma falha: a mensagem espera por ela.

- **ntfy**: instale a aplicação ntfy no telemóvel, subscreva um tópico e escreva o mesmo em **Tópico**. Num servidor público, quem souber o tópico lê as suas mensagens: escolha um nome impossível de adivinhar.
- **Webhook**: um endereço que recebe o resultado, para as suas próprias ferramentas.
- **S.O.K Server**: o seu endereço e a sua **Chave de organização**, criada no S.O.K em «Organização automática». O que é entregue fica logo arrumado na sua biblioteca.

Guarde e clique em **Enviar um teste** para verificar que chega.

## Aspeto

Estas escolhas só se aplicam **a este navegador**:

- **Tema**: **Cais de noite** (escuro), **Cais de dia** (claro) ou **Auto** para seguir o seu sistema;
- **Idioma**: por predefinição, o do seu navegador.

## Acesso ao cais

**Mudar a palavra-passe**: escreva a atual e depois a nova, com pelo menos 8 caracteres. Todos os dispositivos têm de voltar a iniciar sessão, incluindo este.

## Tokens API

Os tokens permitem à linha de comandos e aos seus scripts usar o Fret sem navegador. Dê um nome ao token, clique em **Criar** e depois em **Copiar**: é mostrado **uma só vez**. **Revogar** elimina-o, e os scripts que o usavam perdem o acesso de imediato.

<div class="more"><b>Para saber mais</b><p>A documentação técnica (em inglês), para os detalhes e as definições avançadas: <a href="https://opalehq.github.io/fret/use/settings/">Definições</a> · <a href="https://opalehq.github.io/fret/use/notifications/">Notificações</a> · <a href="https://opalehq.github.io/fret/operate/configuration/">Configuração</a> · <a href="https://opalehq.github.io/fret/api/">API</a></p></div>
