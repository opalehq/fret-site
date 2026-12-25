---
title: Torrents e usenet
description: Magnets, ficheiros .torrent e .nzb, confiados ao cliente que já utiliza.
order: 6
---

O Fret não é um cliente de torrents nem um cliente de usenet: **comanda o que já utiliza**. Adicione um magnet, um `.torrent` ou um `.nzb` ao lado das suas ligações; o cliente transfere-o, o Fret acompanha-o no cais e depois arruma-o no armazém.

| Cliente | Versão | O que transporta |
| --- | --- | --- |
| **qBittorrent** | 5.0 ou posterior | Magnets e ficheiros `.torrent` |
| **Transmission** | 4.0.1 ou posterior | Magnets e ficheiros `.torrent` |
| **SABnzbd** | 4.0 ou posterior | Ficheiros `.nzb` |
| **NZBGet** | 24.3 ou posterior | Ficheiros `.nzb` |

Sem cliente de torrents, o AllDebrid ou o Real-Debrid pode tratar dos seus torrents: veja o fim desta página.

## Ligar o seu cliente

No ecrã **Transportadoras**, em **Clientes**, escolha o seu programa, introduza o seu **Endereço** (por exemplo `http://192.168.1.10:8080`) e as suas credenciais, e clique em **Ligar**. Passa a **Ligado** quando está tudo certo.

- **qBittorrent**: ative a interface web e introduza o nome de utilizador e a palavra-passe.
- **Transmission**: ative o acesso remoto e introduza o endereço IP em vez de um nome.
- **SABnzbd**: a chave API está nas definições do programa, em «General».
- **NZBGet**: o nome de utilizador e a palavra-passe estão nas definições do programa, em «Security». Mantenha o histórico ativado: é aí que o Fret encontra as transferências terminadas.

## Deixar o Fret ver os ficheiros

Para arrumar uma transferência, o Fret tem de **ver a pasta do cliente**. Se não tiver o mesmo caminho para os dois, adicione-a em **Correspondência de pastas**.

> **Bom saber** Com o Docker, dê ao Fret e ao cliente uma pasta comum, que contenha também o armazém. Caso contrário, o Fret tem de copiar os ficheiros, e um torrent partilhado ocupa o dobro do espaço. A [documentação](https://opalehq.github.io/fret/use/torrents-usenet/) dá um exemplo para copiar.

## Adicionar uma transferência

Em **Novo envio**, cole magnets entre as suas ligações, ou clique em **Adicionar um .torrent ou .nzb**. Também pode largar os ficheiros na página. Um mesmo envio pode misturar tudo.

Estas encomendas não ocupam **nenhuma porta do cais**, e o gabarito não as abranda: o cliente tem os seus próprios limites.

Para escolher o que parte, ative **Escolher os ficheiros antes da partida**. O torrent espera no cais: abra a encomenda, escolha os ficheiros e faça-a partir.

A página da encomenda mostra também os **Ficheiros**, os **Trackers** e os **Pares** do torrent. **Reter no cais** e **Libertar** colocam-no em pausa e retomam-no no cliente.

## O que chega ao armazém

| | Um torrent | Um `.nzb` |
| --- | --- | --- |
| Quando | Os ficheiros estão completos | O cliente reparou-o e desembalou-o |
| No armazém | Os mesmos ficheiros, sem ocupar o dobro do espaço se as duas pastas estiverem no mesmo disco | Os ficheiros, movidos |
| No cliente | O torrent continua a ser partilhado | Os ficheiros já saíram |

**Eliminar os ficheiros**, no armazém, não interrompe a partilha. Se o cliente transferir diretamente para o armazém, só há um exemplar: o Fret pergunta antes de o eliminar juntamente com o torrent.

## O que o seu cliente já contém

**Ver as transferências** mostra tudo o que o cliente contém, mesmo o que foi adicionado sem o Fret. **Assumir** transforma uma transferência num envio, acompanhado e depois arrumado como os outros.

## Os torrents através de um transitário

O AllDebrid e o Real-Debrid também transferem torrents, do lado deles: cada ficheiro torna-se depois uma encomenda, transportada como uma ligação. Nada é partilhado a partir da sua ligação à Internet.

**Torrents confiados a**, no novo envio, escolhe entre o seu transitário e o seu cliente. A opção predefinida está em **Definições › Portas do cais**.

> **Bom saber** Esta rota foi testada com uma simulação dos dois serviços, não com contas reais. Se algo correr mal com a sua, [diga-nos](https://github.com/opalehq/fret/issues).

<div class="more"><b>Para saber mais</b><p>A documentação técnica (em inglês), para os detalhes e as definições avançadas: <a href="https://opalehq.github.io/fret/use/torrents-usenet/">Torrents e usenet</a></p></div>
