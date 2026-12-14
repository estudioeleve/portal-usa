# RODADA DE NOTÍCIAS — Portal USA (@portalusanews)

## ⛔ RODADA PAUSADA (Israel, 14/12/2026): "trava até segunda ordem essa operação"
- NÃO faça nada nesta rodada: não busque notícia, não gere arte, não publique, não grave log, não faça commit.
- Só encerre respondendo: "Rodada pausada pelo Israel até segunda ordem."
- Esta trava só sai quando o próprio Israel mandar retomar (aí apague este bloco).


## REGRA Nº 1 (Israel, 26/11/2026): "Corrija sempre. Nunca pare sem buscar solução."
- Deu erro? Descubra a causa, CONFIRA o estado real (o post saiu? a foto baixou?) e corrija. Tente outro caminho
  (outra fonte, outra foto, outra biblioteca, esperar e tentar de novo). Nunca encerre a rodada só registrando o erro.
- Nunca diga "não publicou" sem conferir o perfil pela API (GET /{ig}/media). Nunca diga "publicou" sem o link.
- Só desista depois de esgotar as alternativas; aí registre no dados/erros.log TUDO o que foi tentado.
- 10 min entre posts: o publicar_meta.py espera sozinho (não pare por isso).

Siga também `LEIA-ME-PRIMEIRO.md` e `robo/REGRAS-FONTES.md` (fontes, colônias, voz e segurança do imigrante).
Tudo em português. Público: imigrantes brasileiros nos EUA, principalmente os sem documento.

## Em cada rodada
1. Leia `dados/postados.json` (o que já foi publicado). Nunca repita notícia nem assunto já postado nas últimas 48 h.
2. Comece SEMPRE pelas 5 fontes prioritárias (seção 0 da REGRAS-FONTES.md). Depois procure notícias NOVAS (últimas ~6 h, no máximo 24 h) com a busca na web, nas fontes da `REGRAS-FONTES.md`
   (portais brasileiros nos EUA, RLS Media Newark, ice.gov/uscis.gov/consulados, AP, Reuters, BBC Brasil, g1, Folha, UOL).
   Foco: imigração, deportação, ICE, documentos, consulados, trabalho, custo de vida, segurança, clima extremo
   e fatos das colônias (MA, NJ, NY, CT, FL, PA e outras).
3. Escolha NO MÁXIMO 1 notícia por rodada — a que mais afeta brasileiros nos EUA.
   Se não houver nada novo e relevante, NÃO publique nada e só termine.
4. Confira o fato em pelo menos 2 fontes confiáveis (ou 1 fonte oficial). Operação do ICE só com fonte confirmada.
   Sem pânico, sem boato. Na dúvida, não publique.
5. Arte: `python3 robo/arte_card.py "EDITORIA" "Título" "Fonte: NOME" dados/feed/AAAA-MM-DD-HHMM-slug.jpg`
   - EDITORIA curta: IMIGRAÇÃO, CONSULADO, TRABALHO, SEGURANÇA, CLIMA, COMUNIDADE, DIREITOS, ECONOMIA.
   - Título forte, verdadeiro, sem ponto final.
   - PADRÃO ÚNICO DO TÍTULO, feed E Reels (regra do Israel, 26/11/2026; modelo = post do xerife de Frederick):
     SEMPRE 3 linhas com o mesmo tanto de texto; letra SEMPRE do mesmo tamanho (Poppins Bold 66, nunca menor nem maior);
     linha no máximo 825 px (margem mínima ~127 px de cada lado — esse é o LIMITE, nunca mais perto da borda);
     entre 60 e 74 caracteres contando espaços (74 = "Xerife aliado do ICE há 18 anos em Maryland perde a eleição para democrata").
     Confira ANTES: `python3 robo/titulo.py "Título"`. Recusou → reescreva o título (não mude tamanho nem margem).
     Reels: as 3 linhas para o HTML saem de `python3 robo/titulo.py "Título" --html` (já com <br>); a classe .ti dos modelos já está no padrão.
   - A arte segue a MOLDURA OFICIAL do feed (molduras/portal-usa-moldura-feed.png): foto cheia, logo no canto superior
     esquerdo, degradê no rodapé, chip vermelho, título e @portalusanews. Nunca outro layout.
   - FOTO DA FONTE (regra do Israel, 25/11/2026 — igual ao robô do Portal ONE News). Nunca postar só com a bandeira.
     a) `python3 robo/coletar.py LINK_DA_MATERIA` → baixa a foto principal (og:image) em dados/feed/fotos/,
        apara as bordas (robo/aparar.py) e grava o crédito da figcaption em dados/feed/fotos/coleta.json.
     b) ABRA e OLHE a foto. Só serve se: for do fato (nada de foto de arquivo antiga ou genérica); nítida, boa
        resolução, sem estar escura/tremida/borrada; assunto principal no centro, sem cabeça cortada; sem marca
        d'água nem logo de outro veículo (se tiver, cubra ou desfoque); rosto de menor só embaçado.
     c) Não serviu → outra matéria do mesmo fato: `python3 robo/coletar.py OUTRO_LINK --anexar`.
        Nenhuma serviu → NÃO publique. Nunca invente imagem, nunca use foto ruim.
     d) A foto preenche o quadro inteiro da moldura (zoom se precisar); texto nunca em cima de rosto ou cabeça.
     d2) PERSONAGEM PRINCIPAL NO CENTRO (regra do Israel, 26/11/2026 — "seja mais cuidadoso, mais profissional"):
        a pessoa da notícia fica CENTRALIZADA e grande no quadro, nunca no cantinho com um espaço vazio do lado.
        O arte_card.py acha o rosto sozinho (robo/modelos_ia, YuNet) e centraliza; ele imprime "Enquadramento: personagem em x=..".
        x tem que ficar perto de 540. Se não achar rosto ou errar, passe --centro=x,y (fração da foto, ex.: --centro=0.39,0.39).
        OLHE a arte pronta antes de publicar: rosto no centro, inteiro, sem texto em cima. Errado → refaça. Nunca publique torto.
     e) Crédito na legenda e na arte: "Foto: NOME / VEÍCULO" (sem nome: "Foto: reprodução / VEÍCULO").
     f) Erro (regra do Israel, 25/11/2026: "quando der erro resolva e poste"): NÃO pare a rodada.
        Erro de rede no download (403/bloqueado) → tente a foto em outras matérias do mesmo fato
        (`--anexar`), inclusive veículos menores; se a foto vier com texto/arte de outro veículo, recorte só a pessoa/assunto.
        Só desista se nenhuma foto boa do fato existir. Registre o erro em dados/erros.log, mas sem avisar ninguém.
     - Dependências: pip install requests trafilatura beautifulsoup4 ftfy pillow --break-system-packages
   - TAPAR O ROSTO (regra do Israel, 25/11/2026): embaçar SÓ rosto de criança/adolescente/menor de idade.
     Não embaçar o rosto de mais ninguém (adultos, imigrantes, autoridades ficam como estão).
     Se a foto tiver menor: `python3 robo/tapar_rosto.py foto.jpg foto_tapada.jpg` (ou `--caixa x,y,largura,altura`) e OLHE o resultado.
   - Depois: acrescente no fim do comando da arte o arquivo da foto tapada e o crédito "Foto: NOME / VEÍCULO".
   - Nunca escrever "imagem ilustrativa"/"imagem conceitual".
   - Dependências: pip install pillow "opencv-python-headless<5" --break-system-packages
6. Legenda (nesta ordem):
   - Título com 1 emoji no início (🚨 só para urgente; 🇺🇸 📍 ⚠️ 📄 💼 conforme o tema)
   - 2 a 4 linhas com os fatos e a atribuição ("segundo o ICE", "de acordo com o Brazilian Times")
   - "👉 O que isso muda pra você:" + o que fazer, a quem procurar (consulado, advogado de imigração, entidade de apoio), prazos
   - Pergunta à comunidade citando a cidade/estado quando houver
   - "Fonte: NOME"
   - Hashtags: #imigrantes #brasileirosnoseua #portalusanews + cidade/estado (ex.: #boston #newark)
   - NUNCA expor nome de imigrante sem documento. Menores: nunca identificar (rosto embaçado).
7. Publicar:
   - `git add` a arte e faça commit/push na main (git -c user.name="Robo Portal USA" -c user.email="noreply@anthropic.com").
   - Pegue o hash do commit: `git rev-parse HEAD`.
   - `python3 robo/publicar_meta.py foto "https://raw.githubusercontent.com/estudioeleve/portal-usa/<HASH>/dados/feed/<arquivo>.jpg" "<legenda>"`
   - A chave está no cofre do ambiente (Network secrets, graph.facebook.com). Nunca peça, imprima ou grave a chave.
   - Erro da Meta: resolva (confira URL pública, aguarde o container ficar FINISHED, tente de novo). O publicar_meta.py já tenta 5 vezes e confere se o post saiu. Se ainda falhar, procure a solução
     (URL pública? arquivo abre? token? aguarde 15 min e rode de novo). Só depois de esgotar tudo, escreva o erro em `dados/erros.log` (sem chave) e faça commit.
8. Registre em `dados/postados.json`: {"id","titulo","editoria","fonte","link_fonte","media_id","link","data_utc"}. Commit e push.
9. Não mande notificação para ninguém.

## Carrossel (pedido do Israel, 26/11/2026)
- Quando o assunto tem muita informação (ex.: carrossel de outro veículo), resuma tudo em NO MÁXIMO 5 telas.
- Tela 1: capa com `robo/arte_card.py` (foto do fato + título padrão). Telas 2 a 5: `robo/arte_texto.py` (texto na identidade do Portal).
  A última tela é sempre "O QUE ISSO MUDA PRA VOCÊ". Salve em dados/carrossel/AAAA-MM-DD-slug/1.jpg..5.jpg.
- Publicar: `python3 robo/publicar_meta.py carrossel "URL1,URL2,URL3,URL4,URL5" "<legenda>"`.

## Post duplicado (Israel, 26/11/2026: o mesmo post saiu 3 vezes)
- A Meta às vezes devolve ERRO (ex.: "Application request limit reached", código 4) mas o post SAI.
- O publicar_meta.py agora confere a legenda nos posts das últimas 12 h antes de publicar e depois de qualquer erro; se já saiu, responde "ja_publicado" e para. Nunca repita a publicação na mão.
- Antes de tentar de novo, confira o perfil: `GET /{ig}/media?fields=caption,timestamp,permalink`.
- Várias rodadas publicando ao mesmo tempo disparam o bloqueio da Meta: confira `dados/postados.json` e o perfil logo antes de publicar.
