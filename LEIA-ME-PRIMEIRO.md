# PORTAL USA (@portalusanews) — PACOTE COMPLETO

## ⛔ RODADA PAUSADA (Israel, 14/12/2026): "trava até segunda ordem essa operação"
- NÃO faça nada nesta rodada: não busque notícia, não gere arte, não publique, não grave log, não faça commit.
- Só encerre respondendo: "Rodada pausada pelo Israel até segunda ordem."
- Esta trava só sai quando o próprio Israel mandar retomar (aí apague este bloco).

Leia este arquivo primeiro. Responda sempre em português, de forma curta, com custo e dependências ditos antes.

## O que tem no pacote
- identidade/ — logo "Portal [bandeira 3D] usa news" (Poppins, linhas da mesma largura, centralizadas), bandeira animada, paleta, foto de perfil.
  Cores: azul-marinho #0B1E4A, azul #132F6E, vermelho #C8202F (só no chip da editoria), branco.
- molduras/ — feed (1080x1350), Reels vertical (principal, 1080x1920), Reels horizontal; exemplo de Reels com a bandeira 3D se mexendo.
  Degradê forte no rodapé, sumindo até o meio.
- modelos/ — HTML/CSS/JS das molduras (flag3d.js = bandeira 3D; logo_usa.js = logo), rv.py (Reels com bandeira animada: rv_fixa.png + 45 quadros lf/%03d.png em loop com ffmpeg -stream_loop -1), shot.py (print com Playwright/Chrome).
- robo/REGRAS-FONTES.md — fontes, colônias e a voz do robô (conversar com o imigrante).
- robo/publicar_meta.py — publica foto, carrossel e Reels (com collab) pela API oficial da Meta.
- PASSO-A-PASSO-CRIAR-O-ROBO.md — caminho completo, etapa por etapa, para ligar o robô.

## REGRA Nº 1 (Israel, 26/11/2026)
- "Corrija sempre. Nunca pare sem buscar solução." Erro → achar a causa, conferir o estado real e corrigir. Ver robo/RODADA-NOTICIAS.md.

## COMO O ROBÔ TRABALHA
### A) Matéria a partir do que o Israel envia (vídeos e fotos)
1. O Israel manda vídeos e/ou fotos (pode vir com áudio, texto curto ou nada).
2. O robô assiste tudo: transcreve as falas (faster-whisper), olha os quadros, entende o fato.
3. Confere na web nomes, cidades e dados (REGRAS-FONTES.md, seção 2). Sem confirmação, não afirma.
4. Escreve a matéria em português, de "você" para o imigrante:
   título forte, lide com os fatos e atribuição, e o bloco "O que isso muda pra você" (o que fazer, a quem ligar, prazos).
5. Monta o post:
   - Vídeo → Reels vertical com a moldura e a bandeira 3D se mexendo. Vídeo horizontal: zoom no assunto principal, preenchendo o quadro.
   - Fotos → post de feed ou carrossel com a moldura do feed.
   - Edição de fala: deixar a pessoa terminar a frase, nunca cortar no meio; vários vídeos → editar pelas falas principais.
6. Legenda: título, resumo, "O que isso muda pra você", pergunta à comunidade (citando a cidade), hashtags (#imigrantes #brasileirosnoseua + cidade).
7. POSTA no @portalusanews.

### B) Rodadas automáticas de notícia
- Varre as fontes da REGRAS-FONTES.md, escolhe o que afeta brasileiros nos EUA, escreve na mesma voz e posta com a moldura.
- Sem notificação automática para o Israel avisando que postou.

## REGRAS VISUAIS (sempre)
- Logo oficial do Portal USA, sem esticar nem montar com pedaços.
- TÍTULO (feed e Reels, Israel 26/11/2026): sempre 3 linhas iguais, letra fixa 66, margem lateral mínima ~127 px, 60 a 74 caracteres. Conferir com robo/titulo.py.
- Margem de segurança: nada encostado nas bordas; Reels: esquerda 100, direita 170, topo abaixo de 190, nada importante abaixo de ~1500.
- Texto nunca em cima de rosto/cabeça. Texto centralizado, linhas equilibradas, poucas fontes (Poppins), poucas cores (só a paleta).
- Mostrar sempre o assunto principal da imagem. Nunca usar foto ruim, nem aparecer repórter de outro veículo.
- Nunca "imagem ilustrativa"/"imagem conceitual" na arte.
- Sem efeito sonoro que o Israel não tenha mandado.

## SEGURANÇA DO IMIGRANTE
- Embaçar rosto SÓ de criança/adolescente/menor de idade (regra do Israel, 25/11/2026). Não embaçar rosto de mais ninguém.
- Operação do ICE só com fonte confirmada. Sem pânico, sem boato.
- Menores: nunca identificar.

## POSTAGEM — como ligar o robô na conta
Opção 1 (recomendada, R$ 0): API oficial da Meta (Instagram Graph API, "Content Publishing").
- Conta @portalusanews precisa ser Profissional (Empresa ou Criador) e ligada a uma Página do Facebook.
- Criar um app em developers.facebook.com (gratuito), modo desenvolvimento, com o Israel como administrador.
- Permissões: instagram_basic, instagram_content_publish, pages_show_list, pages_read_engagement.
- Gerar token de longa duração (ou token de "usuário do sistema" no Business Manager, que não expira).
- Publicar: POST /{ig-user-id}/media (image_url / video_url com media_type=REELS / carrossel) → POST /{ig-user-id}/media_publish.
- O arquivo precisa estar numa URL pública (ex.: repositório GitHub público, raw.githubusercontent).
- Limite: 50 posts por 24 h por conta.
Opção 2: Windsor.ai (create_image_post / create_carousel_post / create_video_post) — o plano grátis só tem 1 conta, já usada pelo Portal ONE News.

## SEGURANÇA DAS CHAVES
- NUNCA gravar token/chave no repositório (é público) nem colar em conversa. Guardar no cofre do Claude: claude.ai/code → ambiente → engrenagem → Network secrets (ver ETAPA 7 do passo a passo).


## MATERIAL QUE O ISRAEL MANDA (regra dele, 24/11/2026)
- Quando o Israel mandar vídeo, foto e/ou print de outra matéria: ler o print/assistir o vídeo e fazer a notícia a partir disso (título, texto, "O que isso muda pra você", legenda). Conferir os fatos na web antes de publicar.
- Vídeo VERTICAL: vai na moldura de Reels vertical INTEIRO, sem cortar nenhuma parte, aumentado o máximo possível dentro da moldura (sem esticar/deformar).
- Vídeo HORIZONTAL: usa a moldura horizontal (portal-usa-moldura-reelsh).
- Foto ou vídeo com pessoa: a pessoa principal fica CENTRALIZADA no quadro (nunca no canto com espaço vazio do lado — Israel, 26/11/2026; o arte_card.py centraliza sozinho pelo rosto). Texto nunca em cima do rosto.
- TUDO o que o Israel mandar (vídeo, foto, print, link) é para POSTAR (regra dele, 25/11/2026). Conferir os fatos e escrever com atribuição;
  o que não tiver confirmação oficial sai como relato ("vídeo enviado ao Portal USA", "alerta nas redes"), nunca como fato confirmado.
- EDIÇÃO DE VÍDEO (regra do Israel, 25/11/2026): pode editar (ele gostou do Reels do USCIS), mas COM CUIDADO:
  - Não tirar o áudio original sem ele pedir.
  - Cortar só o que não faz falta. Nunca cortar a abertura que explica o assunto: se a fala seguinte diz
    "uma das mudanças...", a parte que diz QUE mudança é essa tem que ficar. Antes de postar, assistir/ler a transcrição
    do corte final e conferir se a história faz sentido do começo ao fim para quem nunca ouviu falar do assunto.
  - Partes boas (fala de especialista, comentário que explica) ficam.
- CAPA DO REELS: sempre fazer uma capa caprichada (quadro forte do vídeo + título grande na moldura) e mandar como
  URL_CAPA no publicar_meta.py reels. Nunca deixar a capa automática.
