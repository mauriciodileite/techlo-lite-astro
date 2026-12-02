---
title: "Como Editar Reel de Chaveamento com IA: Claude, Remotion e ElevenLabs (O Que Funcionou e O Que Deu Errado)"
metaTitle: "Como Editar Reel de Chaveamento com IA | Maurício Leite"
description: "Como transformei um formato de reel mata-mata do Instagram em um vídeo editado pelo Claude com Remotion, ffmpeg e voz do ElevenLabs. A gravação tinha 4 minutos e o vídeo final ficou com 2 min 9 s — aqui estão os acertos, os erros e o que muda na próxima vez."
metaDescription: "Veja como editei um reel de chaveamento (mata-mata) com IA usando Claude, Remotion, ElevenLabs e ffmpeg: bastidores, erros de Whisper e render, e acertos."
image: "/images/blog-post/como-editar-reel-de-chaveamento-com-ia.webp"
imageAlt: "Como editar reel de chaveamento com IA usando Claude, Remotion, ElevenLabs e ffmpeg — ilustração editorial por Maurício Leite"
date: 2026-12-02
author: "Maurício Leite"
avatarUrl: "/images/perfil.jpg"
categories:
  - "Vídeos com IA"
tags:
  - "Reels com IA"
  - "Chaveamento"
  - "Remotion"
  - "Claude Code"
  - "ElevenLabs"
  - "FFmpeg"
  - "Edição de Vídeo"
  - "Skill de IA"
keywords:
  - "como editar reel de chaveamento com ia"
  - "reel de chaveamento instagram"
  - "editar reels com claude e remotion"
  - "video mata mata instagram com ia"
  - "remotion elevenlabs ffmpeg edicao automatica"
  - "automatizar edicao de reels com ia"
readTime: 6
featured: true
draft: false
---

**Resumo:** como transformei um formato de reel que vi no Instagram (o chaveamento de mata-mata) num vídeo editado pelo Claude com [Remotion](/blog/como-fazer-video-de-motion-com-ia/), com as perguntas feitas por uma voz do [ElevenLabs](/blog/como-fazer-anuncio-formato-podcast-ia/). A gravação tinha 4 minutos e o vídeo final ficou com 2 min 9 s. Aqui estão os acertos, os erros e o que muda na próxima vez.

---

## De onde veio a ideia do reel de chaveamento

Vi um reel da Luíza Cureau (@lucureau) com a pergunta "O que é PIOR para crescer no Instagram?". Ela fica sentada falando para a câmera e, por cima, um chaveamento de 16 opções vai sendo preenchido como num torneio de mata-mata. A cada confronto ela escolhe a pior das duas, a etiqueta vencedora muda de cor (branco, amarelo, laranja, vermelho) e no fim sobra uma "campeã". Quando analisei, o vídeo tinha 90 segundos e mais de 30 mil reproduções em menos de 12 horas.

O que me chamou atenção foi o custo de produção. É uma gravação só, sem B-roll, com a câmera parada. Todo o trabalho está no gráfico, e gráfico é exatamente o que dá para automatizar.

O formato também segura a pessoa até o fim: desde o primeiro segundo fica no ar a pergunta "qual vai ganhar?". E como a escolha final é discutível de propósito, quem discorda vai comentar. Na nossa base de estruturas de anúncio isso se encaixa no que chamamos de Matriz 8, curiosidade com revelação parcial.

---

## A análise da referência com yt-dlp, Apify, ffmpeg e Neo4j

Pedi ao Claude para analisar o reel. O kit que montei para isso é este:

| Ferramenta | Para quê |
|---|---|
| yt-dlp | baixar o vídeo com áudio |
| Apify (extrator de transcrição do Instagram) | transcrição e métricas do post |
| ffmpeg | tirar frames e montar uma folha de contato |
| [Neo4j](/blog/melhor-configuracao-agentes-ia-whatsapp-grafos-neo4j/) | consultar as matrizes de anúncio |

Na primeira tentativa o Claude não consultou a [memória do projeto](/blog/mem0-open-source-architecture-and-self-hosting-guide/), onde eu tinha acabado de registrar esse kit. Ele usou o vídeo que vem de um scraper do Instagram, que chega sem áudio, e fez a análise só pelas imagens. Tive que chamar a atenção e ele refez com o kit completo. Fica a lição: se a memória existe, a primeira coisa a fazer é consultá-la.

Outro detalhe: a transcrição do Apify trouxe o texto certo, mas os tempos vieram errados, como se a fala inteira coubesse em 30 segundos de um vídeo de 90. Serviu para o roteiro, não para a sincronia.

Com a análise pronta, o Claude criou uma [skill nova](/blog/como-transformei-um-reel-3d-em-uma-skill-de-ia/), a `editar-reels-chaveamento`, com as medidas do formato, as cores de cada rodada e um modelo de código para o Remotion.

---

## O roteiro: eu respondo, a voz de IA no ElevenLabs pergunta

Escolhi o tema "O que é PIOR para seu [agente de IA no WhatsApp](/agente-de-ia-para-whatsapp/)?" e decidi mudar uma coisa em relação à referência: em vez de eu ler as duas opções, quem pergunta é uma voz do ElevenLabs. Eu gravo só as respostas.

Mandei os confrontos que eu tinha em mente e o Claude apontou três coisas antes de eu gravar:

1. Eu tinha mandado 9 confrontos, e o chaveamento só comporta 8 na primeira rodada (16 opções). Cortamos um que repetia outro ("agente no n8n ou no Claude" era quase igual a "automação no n8n tradicional ou com Claude Code").
2. Como a pergunta é "o que é PIOR", a resposta tem que ser a opção ruim. Duas respostas minhas pareciam invertidas, e conferimos uma por uma.
3. Na semi e na final eu tinha repetido confrontos das quartas. Ele me lembrou que ali só se enfrentam os vencedores da rodada anterior e remontou a chave comigo.

Para sincronizar as duas vozes, o roteiro do teleprompter ficou assim: antes de cada resposta, um sinal de silêncio. Eu fico quieto olhando para a câmera com cara de quem está pensando e depois respondo. Na edição, a pergunta entra dentro dessa pausa. A pausa começou com 4 segundos, mas a primeira pergunta gerada já tinha 3,4. Depois de gerar todas (de 3,4 a 6,2 segundos), subimos para 7. Pausa sobrando dá para cortar, pausa faltando não dá para esticar.

A voz escolhida foi a Nina, no modelo Eleven v4. O Claude gerou primeiro uma pergunta só, para eu aprovar antes de gastar crédito com as 15. Colocamos reticências antes do "ou", para ela fazer um suspense, e frases de abertura na semifinal e na final. Ficou natural.

---

## A edição no Remotion: Whisper, enquadramento e tempo de render

Gravei, deu quase 4 minutos (239 segundos) e entreguei o arquivo. Aqui vieram os maiores tropeços.

O primeiro foi a transcrição. O Whisper, que roda no meu PC, inventou frases repetidas durante os silêncios longos: "Após finalizar, você fica escravo da empresa" aparecia seis vezes, sendo que eu falei uma. Com isso, os tempos das palavras não serviam. A saída foi achar as respostas pelo volume do áudio (o filtro `silencedetect` do ffmpeg) e conferir a ordem pelo roteiro. Isso funcionou, mas antes o Claude perdeu tempo tentando transcrever trecho por trecho, e cada trecho demorava. Reclamei, ele juntou só as falas num áudio curto e transcreveu de uma vez.

O segundo foi o enquadramento. Gravei num close, com o rosto bem no meio da tela, e sobrou pouco espaço embaixo para o chaveamento. A solução foi subir o vídeo uns 230 pixels e usar a parte de baixo para as etiquetas.

O terceiro foi o render. A montagem tinha 30 cortes dentro do arquivo original e, para preencher o espaço que sobrou embaixo, uma segunda cópia do vídeo desfocada no fundo. Cada quadro lia o vídeo duas vezes. O render levou 33 minutos, quando o Claude tinha estimado entre 5 e 8. Eu queria bater recorde de edição rápida, e esse foi o ponto que mais irritou.

O vídeo final ficou com 2 min 9 s: em cada confronto, a Nina pergunta enquanto aparece eu pensando, depois vem a minha resposta e a etiqueta vencedora acende com um "pop". No fim, o chaveamento desfoca e aparece o card "Memória tradicional".

Postei. Depois de publicado, percebi duas falhas: uma das perguntas da Nina ficou sem a minha resposta, e as palavras do lado esquerdo do chaveamento ficaram cortadas na tela do celular. Não refiz, mas tudo isso já entrou na skill para a próxima vez.

---

## O que deu certo e o que deu errado

| Etapa | Deu certo | Deu errado | O que muda na próxima |
|---|---|---|---|
| Análise da referência | O kit (yt-dlp, Apify, ffmpeg, Neo4j) entregou vídeo, texto, métricas e matriz | A primeira análise ignorou a memória e usou um vídeo sem áudio | Consultar a memória do projeto antes de qualquer análise |
| Transcrição da referência | O texto veio certo e serviu para entender o roteiro | Os tempos vieram errados | Usar a transcrição só para o texto |
| Roteiro | A IA achou o confronto sobrando, as respostas invertidas e a chave mal montada antes da gravação | Eu montei a semi e a final repetindo as quartas | Mandar só os confrontos da primeira rodada e decidir os vencedores com a chave desenhada |
| Voz das perguntas | Nina no Eleven v4, com reticências antes do "ou"; testada com uma pergunta antes de gerar todas | Nada | Manter a voz e a regra de testar uma antes |
| Pausas no teleprompter | Com 7 s coube qualquer pergunta | A primeira medida (4 s) era curta demais | Gerar as perguntas antes e definir a pausa pela mais longa |
| Achar as respostas na gravação | O detector de silêncio do ffmpeg acertou as 15 falas | O Whisper inventou repetições nas pausas, e transcrever trecho por trecho foi lento | Usar o detector de silêncio desde o início e ouvir o áudio montado antes do render |
| Enquadramento | Subir o vídeo liberou a parte de baixo | O close deixou pouco espaço | Gravar mais aberto, com espaço abaixo do peito |
| Chaveamento | As cores por rodada, o destaque do confronto da vez e o card final funcionaram | As palavras da esquerda ficaram cortadas no celular | Margem de pelo menos 48 px nas bordas e nomes mais curtos |
| Render | O arquivo saiu completo, com vídeo e áudio | Levou 33 minutos | Cortar o vídeo antes com ffmpeg e trocar o fundo desfocado por uma cor fixa |
| Resultado | 2 min 9 s, a partir de uma gravação de 4 min; aprovado e postado | Uma resposta não entrou no vídeo | Conferir os 15 encaixes de pergunta e resposta antes do render |

---

## O que eu levo desse processo de edição com IA

O formato funciona e a parte criativa saiu como eu queria. Usar a IA para perguntar deixou o vídeo com cara de conversa, e o Claude ajudou de verdade no roteiro: pegou erros que eu teria gravado. Onde ele errou foi em pular a memória na análise e em subestimar o tempo de render.

Da próxima vez, o processo começa pela memória, as perguntas são geradas antes da gravação, o vídeo é cortado com ffmpeg antes de entrar no Remotion, e ninguém renderiza nada sem antes ouvir os 15 encaixes de pergunta e resposta.
