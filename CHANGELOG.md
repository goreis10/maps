# Maker Map — Notas de versão

Numeração no estilo iOS (`MAIOR.MENOR.CORREÇÃO`). A convenção está descrita em
`CLAUDE.md`, seção “Versioning — iOS-style”. Versão mais recente primeiro.

---

## Maker Map 3.15.1

Esta atualização inclui os seguintes aprimoramentos e correções de erros:

- **Abrir um projeto salvo ou usar "Restaurar padrão" não muda mais a ordem
  das vias.** Antes, mesmo sem nada marcado em Sobre a máscara, essas duas
  ações reorganizavam as camadas: as ruas passavam a ser desenhadas por cima das
  avenidas, e as avenidas por cima das rodovias, nos cruzamentos.
- Em **Sobre a máscara**, marcar e depois desmarcar um grupo de vias agora
  devolve cada via exatamente à posição original.
- O mesmo vale para "Demais rótulos": ao desmarcar, eles voltam à posição de
  antes, em vez de ficarem acima dos nomes de rua e de cidade — o que mudava
  quais nomes apareciam quando dois disputavam o mesmo espaço.

---

## Maker Map 3.15 — Vias por tipo

Esta atualização inclui os seguintes aprimoramentos e correções de erros:

- **A seção Vias da Edição agora mostra os sete tipos de via**, cada um com cor,
  espessura, opacidade, contorno e liga/desliga próprios: Autoestradas (em
  Rodovias); Expressas, Primárias, Secundárias e Terciárias (em Avenidas);
  Locais e Serviço (em Ruas). Antes só apareciam três.
- **Os grupos continuam lá.** A linha de cada grupo (Rodovias, Avenidas, Ruas)
  muda todos os tipos dele de uma vez; depois, qualquer tipo pode ser ajustado
  sozinho. Quando os tipos de um grupo estão diferentes entre si, a cor do grupo
  fica com borda tracejada e o slider fica esmaecido; a caixa de liga/desliga
  fica "meio marcada" quando só alguns tipos estão ligados.
- Antes, o controle "Primárias" também pintava as vias expressas, as secundárias
  e as terciárias, e "Locais" também pintava as vias de serviço, porque o mapa de
  fundo desenha esses tipos juntos. Agora cada um é separado.
- Sem mexer em nada, o mapa sai exatamente como antes, em todas as paletas e no
  satélite. **Projetos salvos antes desta versão** reabrem iguais: a cor que
  estava em Primárias passa a valer para Expressas, Secundárias e Terciárias, e
  a de Locais para Serviço.
- As vias expressas ficam no grupo Avenidas, e não em Rodovias, porque é assim
  que o mapa de fundo as desenha e é com "Avenidas principais" que elas sobem em
  **Sobre a máscara**.

---

## Maker Map 3.14 — Zoom mais preciso

Esta atualização inclui os seguintes aprimoramentos e correções de erros:

- **Nova velocidade "Preciso"** para o zoom pela roda do mouse e pelo trackpad, em
  **Configurações** (clique no seu nome, no topo). Cada clique da roda aproxima
  metade do que aproxima no Lento. Numa roda comum de PC isso dá mais ou menos
  0,02 de nível de zoom por clique, contra 0,04 no Lento, 0,08 no Médio (o
  padrão) e 0,15 no Rápido; num mouse de Mac os valores são menores, mas a
  proporção entre as velocidades é a mesma.
- **Segure Shift enquanto gira a roda ou rola no trackpad** para um zoom 4×
  mais fino que a velocidade escolhida, só naquele momento. É o jeito de fazer o
  ajuste final do enquadramento sem deixar o zoom do dia a dia lento. Vale para
  roda de PC, mouse de Mac e trackpad.
- Antes, segurar Shift não fazia nada com a roda do mouse: a maioria dos
  navegadores transforma Shift+roda em rolagem para o lado, que o mapa ignorava.

---

## Maker Map 3.13 — Pacote para apresentação

Esta atualização inclui os seguintes aprimoramentos e correções de erros:

- **Novo botão "Pacote para apresentação (.zip)"**, na gaveta Exportar imagem. Ele
  baixa um .zip para você entregar a outro Claude e receber de volta os slides de
  PowerPoint prontos: envie o arquivo e escreva *"Siga o arquivo
  instrucoes.md"*.
- **Dentro do .zip:**
  - `mapa.png` — **a mesma imagem** que o botão Exportar imagem geraria, no
    tamanho escolhido na gaveta e com as legendas dentro dela, **sempre em PNG**
    (WebP não entra no PowerPoint);
  - `dados.json` — as áreas (por grupo e uma a uma, com hectares e a cor que
    cada uma tem no mapa), os raios e as isócronas desenhados e as imagens de KMZ
    visíveis;
  - `instrucoes.md` — o texto que diz ao Claude que slides montar e com que
    regras: usar os números exatamente como vieram, não esticar nem cortar a
    imagem, não tirar conclusões que os dados não sustentam;
  - com o **Mapa de renda ativo**, também a **planilha da análise**, e o
    dados.json traz os mesmos números dela, já formatados como no Excel.
- **Só entra o que está no mapa.** Grupo desligado, raio sem o botão ligado,
  isócrona escondida e imagem de KMZ oculta ficam fora, porque o pacote descreve
  a imagem que vai junto.
- **As premissas e os avisos da renda viajam junto.** Se a análise tem um aviso
  (por exemplo, "não use estes números como fechados" num raio pequeno demais),
  as instruções mandam deixá-lo **visível no slide**, perto dos números, e não
  em nota de rodapé.
- **A proporção da imagem é avisada.** Se o mapa não está em 16:9, as instruções
  pedem para manter a proporção e deixar margem, em vez de esticar ou cortar.
- **Correção em Exportar dados:** a isócrona do Mapa de renda não sai mais no
  GeoJSON quando está escondida — ao voltar do modo Isócrona para Raio ela some
  do mapa, mas continuava sendo oferecida para baixar.

---

## Maker Map 3.12 — Novidades

Esta atualização inclui os seguintes aprimoramentos e correções de erros:

- **Janela de Novidades.** Depois de cada atualização, o Maker Map abre uma vez
  uma janela com o que mudou, versão por versão, da mais nova para a mais
  antiga. **Continuar**, o **×** ou a tecla Esc fecham.
- **Quem entra pela primeira vez não vê a janela**: ela só aparece para quem já
  usava o Maker Map antes da atualização.
- **Configurações mostra a versão em uso** (role até o fim da janela) e tem o
  botão **Ver novidades**, para abrir a lista quando quiser.
- A lista traz todas as versões desde a 1.0, em frases curtas. As notas
  completas de cada versão continuam neste arquivo.

---

## Maker Map 3.11 — Imagem do KMZ no mapa

Esta atualização inclui os seguintes aprimoramentos e correções de erros:

- **A planta que vem dentro do KMZ agora aparece no mapa.** Um KMZ do Google
  Earth pode trazer, além do perímetro, uma **imagem posicionada** sobre o
  terreno: a planta humanizada de um loteamento, uma foto de drone. Até aqui o
  perímetro entrava e a imagem era **descartada sem aviso**. Agora ela entra no
  lugar certo, posicionada pelos mesmos quatro cantos que o Google Earth usa.
- **A imagem fica logo acima da máscara**, então não é escurecida, e **abaixo
  do raio, do censo, da isócrona e das áreas**, para não esconder o ponto central
  e a legenda do raio nem os pontos do censo. Onde a imagem é transparente, o
  mapa continua aparecendo.
- **Ao importar, o preenchimento da área é desligado**, porque ele tingiria a
  planta com a cor da cidade. A mensagem da importação avisa; quem quiser o
  preenchimento de volta religa em **Edição › Por cidade**.
- **Ela pertence ao grupo do KMZ.** Desligar o grupo no painel desliga a imagem;
  excluir o grupo exclui a imagem. Um KMZ que só tem a imagem, sem perímetro,
  também entra, num grupo próprio, e o mapa se enquadra nela.
- **Nova seção na Edição: Imagens do KMZ.** Aparece quando há imagem e permite
  mostrar ou ocultar cada uma e ajustar a opacidade. A transparência definida no
  Google Earth é respeitada na importação.
- **Entra na imagem exportada.** Na exportação a planta sobe para a resolução
  mais alta que tiver, então um PNG em 4× sai com a planta nítida, não com a
  versão da tela.
- **Salvar Projeto guarda a imagem.** Ela fica num armazenamento próprio do
  navegador, separado da lista de projetos (que não teria espaço para ela). Se
  o navegador recusar, o projeto é salvo mesmo assim e a mensagem diz que ele
  vai reabrir sem a imagem. Um projeto aberto em outro computador também avisa,
  pelo nome, qual imagem não está ali — e abre normalmente sem ela. Salvar
  enquanto a imagem ainda está carregando não a perde; se ela não conseguir
  abrir (memória do navegador), continua guardada no projeto e a mensagem diz
  isso, em vez de culpar o armazenamento.
- **Imagem muito grande é reduzida na entrada** para no máximo 4.096 pixels no
  lado maior. A planta humanizada do CJARDIM, de 9.591 × 9.273 pixels, entra com
  4.096 × 3.960, cerca de meio metro por pixel no terreno: mais detalhe do que
  uma exportação em 3× da área inteira consegue mostrar.
- **O que ainda não entra, e o produto diz qual foi:** imagem que o KMZ aponta
  para um endereço na internet em vez de trazer dentro do arquivo; camadas
  ligadas por *NetworkLink*; e um `.kml` solto, que não carrega a imagem (abra o
  `.kmz`). A imagem também não vai para a exportação de dados (GeoJSON), que é
  só geometria.

---

## Maker Map 3.10 — Cores para daltonismo

Esta atualização inclui os seguintes aprimoramentos e correções de erros:

- **A cor de cada cidade mudou, e era o defeito mais sério de cor do produto.**
  O par roxo/magenta da lista antiga ficava **indistinguível** para quem tem
  protanopia, e o problema começava já na **quarta cidade** de um projeto: duas
  cidades do mapa eram a mesma cor para o cliente daltônico. A lista nova tem
  como base as seis cores de Okabe & Ito, o conjunto de referência para
  daltonismo, e está ordenada de forma que um projeto de três cidades receba as
  três cores mais separadas que existem nela.
- **Projetos salvos não mudam** — cada projeto guarda as cores dele. O que muda é
  a cor que uma cidade **nova** recebe, então um mapa feito de hoje em diante não
  vai parecer com um feito antes.
- **Num mapa com muitas cidades, quem identifica a área é o contorno, não o
  preenchimento.** O preenchimento das glebas é translúcido (32%), e a partir de
  **três cidades** ele já não distingue uma da outra — a cor cheia do contorno
  distingue. Se o mapa tem muitas cidades e ficou confuso, desligar o
  preenchimento em **Por cidade** deixa os contornos falarem sozinhos.
- **Paleta nova na gaveta Cores: Daltonismo.** São treze paletas agora. Ela foi
  desenhada contra simulação das três dicromacias, não a olho: dezesseis pares de
  cor que precisam ser distinguidos — água contra quadra urbana, parque contra
  cidade, nome de parque contra nome de via — foram medidos um por um nas quatro
  visões. O eixo dela é **azul e laranja**, que é o que sobrevive ao daltonismo
  mais comum; nenhum par que carrega informação é vermelho-verde.
- **As faixas de renda já estavam certas** e não mudaram: a escala padrão desde a
  3.0 (âmbar) escurece de ponta a ponta sem voltar atrás, e é isso que faz ela
  sobreviver impressa em preto e branco. A escala "semáforo", que continua a um
  clique, sobe e desce — e agora há número para dizer isso.
- O **calor de densidade** ficou como está, mas vale saber: a escala dele não tem
  claridade crescente (ela sobe e desce), então morre impressa em preto e branco.
  Mexer nela muda o mapa de todo mundo e fica para uma versão própria.

---

## Maker Map 3.9 — Exportar dados

Esta atualização inclui os seguintes aprimoramentos e correções de erros:

- **Agora dá para levar as geometrias do mapa embora.** O novo botão **Dados**,
  ao lado de Exportar imagem, abre uma gaveta com uma seção de **arquivos
  GeoJSON** e um botão por camada. Até aqui a geometria só entrava no produto —
  pelo KMZ, pelo desenho, pela isócrona — e não saía por formato nenhum.
- **Oito arquivos, cada um com a sua explicação do lado:** as glebas, os pontos
  de rótulo, os dois raios, as duas isócronas, os setores censitários do recorte
  e um arquivo com tudo junto. GeoJSON abre no QGIS, no ArcGIS, no Google Earth
  Pro e em praticamente qualquer coisa que leia mapa.
- **Botão sem conteúdo fica desabilitado, dizendo por quê.** Um arquivo de zero
  feições abre sem erro e não desenha nada — quem recebesse culparia o próprio
  programa. A contagem de feições aparece ao lado de cada botão e é refeita toda
  vez que a gaveta abre.
- **Os setores do censo saem com a renda já corrigida**, a mesma do painel, e
  cada ponto carrega o mês da moeda e de quem é a renda. O arquivo leva no topo
  os **mesmos três avisos da planilha** — estado que faltou carregar, área sem
  setor censitário e margem de borda —, pelo mesmo motivo: um número em reais não
  pode chegar ao destino sem dizer de quando, de quem e sobre o que ele é.
- **As glebas saem com as coordenadas exatas que entraram.** Arredondar deixaria
  o arquivo uns 40% menor, e a isócrona faz isso de propósito — mas ali a
  coordenada é gerada por roteamento, e aqui é o limite de um imóvel.
- **Nada sai se não estiver no mapa.** Os dois círculos têm centro e raio desde o
  primeiro segundo, e as duas isócronas ficam calculadas depois que você as
  calcula — mas as quatro coisas têm liga/desliga. Antes de publicar, uma sessão
  nova oferecia "Raio da Edição · 100,0 km" e o "Tudo junto" levava em silêncio
  dois círculos no centro de São Paulo; e um projeto reaberto com a isócrona
  escondida oferecia o download dela como se estivesse desenhada.
- **A isócrona é etiquetada com o meio de transporte que gerou o polígono**, não
  com o que está no seletor: dá para trocar de Carro para A pé sem recalcular, e
  o painel avisa que os parâmetros mudaram.
- **O arquivo "Tudo junto" leva as premissas e os avisos das camadas de origem.**
  Ele jogava os dois fora: o arquivo dos setores saía com o mês da moeda e com os
  três avisos, e o "Tudo junto" — justamente o que serve para enviar por e-mail,
  o mais provável de ser repassado — saía sem nada.
- **A isócrona sai cheia**: "dentro de 30 min" é a área toda até 30 minutos, não
  o anel entre 15 e 30. O anel existe para a cor no mapa bater com a legenda, e é
  recurso de desenho.
- A **máscara** e o **mapa-base** não saem, e a gaveta diz por quê: a primeira é
  um polígono do mundo com buracos, e o segundo não é nosso.

---

## Maker Map 3.8.1

Esta atualização inclui os seguintes aprimoramentos e correções de erros:

- **Correções nas notas da versão anterior**, que diziam duas coisas que não se
  sustentam. A 3.8 afirmou que cada uma das 21 cores das duas paletas Moderno é
  "uma mistura declarada" — são **24 misturas e 18 literais** nas duas, e na
  Moderno Claro os literais são a maioria. E afirmou que o verde é "a única cor
  de fora do Modelo Moderno": isso não é verificável, porque o único registro
  desse modelo no código é o tema escuro, e a Moderno Claro usa quatro tons de
  tema claro que não estão registrados em lugar nenhum — três deles aparecem no
  código em outro papel, vindos do deck FIDC.
- **O quadradinho vermelho da paleta Contraste categórico era mentira.** Ele
  mostrava `#E63946`, que é uma cor da interface e não da paleta: o botão
  prometia um vermelho que o mapa nunca pinta. Agora mostra a rodovia dela,
  como nos outros onze botões.
- **A gaveta Cores dizia que parque e vegetação das paletas Mosaico "saem em
  cinza".** Nas duas primeiras saem; na Mosaico Moderno saem em grafite
  azulado. Agora diz o que cada uma faz.
- **Ao reabrir um projeto, a paleta volta sempre ao Padrão.** Isso sempre foi
  assim e não mudou agora, mas vale dito: se você compôs o mapa numa paleta
  escura, ao reabrir o projeto os rótulos do Padrão ficam sobre as cores
  escuras que foram salvas, e o nome de cidade fica ilegível. Reaplique a
  paleta em **Cores** depois de abrir.
- Duas notas técnicas do código prometiam mais do que entregam e foram medidas:
  na Moderno Grafite o contorno escuro separa a via do **prédio**, mas não da
  quadra; e a verificação automática não lia os comentários, então um comentário
  errado passava — agora lê.

---

## Maker Map 3.8 — Moderno Claro e Moderno Grafite

Esta atualização inclui os seguintes aprimoramentos e correções de erros:

- **Duas paletas novas na gaveta Cores: Moderno Claro e Moderno Grafite.** São as
  doze paletas agora. As duas saem do mesmo Modelo Moderno da Mosaico Moderno,
  mas são paletas próprias, não variações dela: as 21 cores foram escolhidas uma
  por uma, cada uma como uma mistura declarada dos tons do modelo com o azul da
  marca, e a conta de cada uma está anotada no código.
- **Nestas duas o laranja fica fora do mapa.** Na Mosaico Moderno ele é o acento e
  pinta as rodovias; aqui nem as rodovias são laranja, porque no produto o laranja
  é o holofote das glebas e uma via nessa cor competiria com elas. Amarelo e
  magenta também ficam de fora.
- **A vegetação sai verde nas duas.** O Modelo Moderno não tem verde, e nas três
  paletas Mosaico parque e mata saem em cinza por isso. Nestas duas a vegetação é
  o verde do Padrão diluído na base — a única cor de fora do modelo, e está dito
  na gaveta.
- **Na Moderno Grafite o contorno das vias é mais escuro que a via**, ao contrário
  do que costuma valer em mapa escuro. É de propósito: nesta paleta as quadras e
  os prédios são mais claros que o fundo, e é o contorno escuro que separa a via
  deles.
- Quatro cores da Moderno Grafite subiram a **um ponto em um canal** do valor da
  folha original — o valor exato da conta que a própria folha declarava. A
  diferença é de 1/255, invisível na tela, e serve para que o comentário do código
  possa ser verificado.

---

## Maker Map 3.7.3

Esta atualização inclui os seguintes aprimoramentos e correções de erros:

- **Mudar a cor de construções em Mapa agora muda o contorno também.** Escolher
  um tom escuro deixava o prédio escuro com um fio claro em volta — o mesmo
  defeito que a versão anterior corrigiu, só que disparado por você. E um projeto
  salvo numa paleta escura, reaberto, podia exibir preenchimento de uma paleta e
  contorno de outra, na tela e na imagem exportada.
- **Trocar de paleta não derruba mais o mapa** se uma paleta vier incompleta. O
  erro de uma camada ficava com essa camada, menos num caso novo, em que podia
  interromper a troca no meio ou deixar a página em branco na abertura.
- **Correções nas notas da versão anterior**, que diziam duas coisas que o
  programa não faz: que uma cor de construções escolhida à mão sobrevivia à troca
  de paleta — não sobrevive, como nos outros seis grupos daquela seção — e que nas
  paletas claras nada mudava, quando os prédios passaram a aparecer de leve onde
  antes eram invisíveis.

---

## Maker Map 3.7.2

Esta atualização inclui os seguintes aprimoramentos e correções de erros:

- **Os prédios passam a seguir a paleta.** Nenhuma das dez paletas pintava as
  construções, então, a partir do zoom 12, elas ficavam com o cinza quase branco
  original do mapa-base. Nas paletas claras isso se dissolvia no fundo e não
  aparecia; nas três escuras — Dark Mosaico, Mosaico Moderno e Dark mode — eram
  manchas claras sobre o fundo escuro, com um fio de contorno claro em volta.
- **O contorno dos prédios também**, não só o preenchimento. Corrigir um e
  deixar o outro teria resolvido metade: o fio continuaria quase branco.
- **Nas paletas claras os prédios passam a aparecer de leve**, onde antes eram
  praticamente invisíveis — blocos tênues do zoom 12 para cima. Vale também para
  projetos salvos, se você reexportar a imagem.
- **O seletor de "Construções" em Mapa passou a dizer a verdade.** Ele nasceu
  mostrando a cor padrão enquanto o mapa exibia outra, e agora acompanha a paleta.
- **Trocar de paleta redefine a cor de construções**, como já fazia com os outros
  seis grupos da seção Mapa: ali a paleta é a base de todos eles. Se você quer uma
  cor de prédio que sobreviva à troca, escolha-a depois de escolher a paleta.

---

## Maker Map 3.7.1

Esta atualização inclui os seguintes aprimoramentos e correções de erros:

- **Corrigido o azul da água na paleta Mosaico Light.** O tom estava um ponto
  fora da mistura que o código dizia estar usando. A diferença é invisível na
  tela; o que muda é que agora a conta pode ser conferida — e passou a ser, a
  cada verificação.
- Nenhuma outra cor mudou, em nenhuma das dez paletas.

---

## Maker Map 3.7 — Mosaico Moderno

Esta atualização inclui os seguintes aprimoramentos e correções de erros:

- **Nova paleta "Mosaico Moderno"** na gaveta Cores, com as cores do *Modelo
  Moderno* — o grafite `#17191E` do relatório, os três tons de base e o laranja
  da marca nas rodovias.
- **É a paleta do modelo, não uma aproximação dela.** 19 dos 20 tons são valores
  literais do material, cada um no papel que já tinha lá: o fundo de slide virou
  o fundo do mapa, a cor de cartão virou parque e contorno de via, e o tom das
  "divisórias e separadores" virou a cor das divisas. O único derivado é a água,
  que é o azul da marca escurecido sobre o fundo.
- **O laranja é o único acento, como o modelo manda.** Ele vai nas rodovias e em
  nada mais. O amarelo fica de fora: o modelo o restringe a formas de gráfico, e
  num mapa não há série de gráfico. Magenta, proibido.
- **Parque e vegetação saem em cinza**, como nas outras duas paletas da marca —
  nenhum dos modelos tem verde. A gaveta avisa. Se precisar de verde num mapa
  específico, a seção **Mapa** da Edição continua ajustando cor por cor.
- As nove paletas anteriores estão intactas; a nova entra logo depois de **Dark
  Mosaico**.

---

## Maker Map 3.6 — Mediana de verdade e aviso de cobertura

Esta atualização inclui os seguintes aprimoramentos e correções de erros:

- **A "Renda mediana" agora é uma mediana.** Ela vinha sendo calculada como uma
  média, e média de renda puxa para cima: num raio de 10 km em Campinas o painel
  mostrava R$ 6.329 onde a mediana é R$ 4.500 — 41% a mais. Em Ribeirão Preto
  eram 38%, num raio de 100 km em São Paulo, 58%. O erro era **sempre para
  cima**, que é o lado perigoso num argumento sobre poder de compra. A média
  continua sendo a média, no mesmo lugar.
- **Novo aviso quando o recorte sai do território coberto.** A base cobre São
  Paulo, Minas e Bahia. Um raio centrado num deles mas que entra no Paraná, em
  Mato Grosso do Sul ou em Goiás contava só os domicílios da parte coberta e
  dividia pela área inteira — em Presidente Epitácio, com 30 km, 57% do círculo
  não tinha dado, e o painel não dizia nada. Agora uma tarja informa a proporção
  e explica que a densidade por km² está subestimada. O aviso vai também para o
  topo da planilha.
- **A faixa de incerteza da borda não imprime mais percentuais absurdos.** Em
  raios muito pequenos o painel chegava a dizer "19.800,0%", o que desacreditava
  justamente o aviso que manda não usar aqueles números.
- **Gleba com furo agora tem o hectare certo.** Um KMZ com área de preservação,
  enclave ou faixa recortada por dentro tinha o tamanho somado como se o furo
  fosse terreno — e o número ia para o cabeçalho, para o rótulo do mapa e para o
  cartão de Novos Negócios. O furo também passou a ser desenhado como furo: em
  alguns arquivos ele aparecia como mancha mais escura.
- **Trocar a paleta não apaga mais as suas cores.** Escolher um conjunto de
  cores em Cores descartava, em silêncio, o que você tinha ajustado em Vias,
  Rótulos e Mapa, e os seletores continuavam mostrando as cores antigas. Com o
  satélite ligado era pior: desligá-lo depois trazia de volta as cores da paleta
  anterior, deixando metade do mapa numa e metade na outra. O botão "restaurar o
  padrão" também passou a devolver a paleta.
- **A legenda sai na imagem no mesmo lugar em que está na tela.** No canto
  inferior direito ela saía 60 px mais baixa no arquivo do que no enquadramento
  que você compôs.
- **Nomes de arquivo e de área com caracteres especiais** deixaram de quebrar a
  página, a lixeira da lista e a troca de cor por cidade.
- **Teclado:** as gavetas fechadas saíram do caminho do Tab. Antes era possível
  tabular para dentro de painéis invisíveis e acionar botões sem ver.
- **Entrar pelo link do e-mail voltou a preservar sua conta.** Quem redefinia a
  senha ou confirmava o cadastro pelo link entrava como se fosse outra pessoa:
  plano gratuito, projetos salvos fora da lista, quadro de Novos Negócios vazio.
  Também era impossível voltar à tela de login para entrar de novo, e quem já
  estava logado clicava no link de redefinir senha e nada acontecia.
- **O plano concedido pelo painel passa a valer.** Conceder o acesso pelo campo
  de função ("Role") não destravava nada para quem tinha se cadastrado pelo
  site. Ninguém perde acesso com esta mudança — ela só concede.

---

## Maker Map 3.5 — Mosaico Light e Dark Mosaico

Esta atualização inclui os seguintes aprimoramentos e correções de erros:

- **Duas paletas novas na gaveta Cores**, as duas com as cores da marca:
  *Mosaico Light* sobre branco e *Dark Mosaico* sobre o chumbo `#1D1D1B` do
  deck. As rodovias saem no laranja MOSAICO nas duas.
- **São a paleta do deck, não uma aproximação dela.** 19 dos 20 tons do Dark
  Mosaico são valores literais do material da marca, cada um no papel que já
  tinha lá: o fundo de slide virou o fundo do mapa, a cor dos cards virou
  parque e contorno de via, a linha de total da tabela virou o contorno das
  rodovias, e a borda tracejada dos raios de 5 e 10 km virou a cor das divisas.
- **O mapa segue as regras do deck.** Laranja é sempre o primeiro destaque, e
  azul, magenta e amarelo não entram em título nem rótulo — só a água fica
  azul, porque água azul não é um acento, é o que a coisa é.
- **Parque e vegetação saem em cinza, e a gaveta avisa.** O deck não tem verde.
  Inventar um faria dela outra paleta, e aí ela não serviria para o que foi
  pedida. Se precisar de verde num mapa específico, a seção **Mapa** da Edição
  continua ajustando cor por cor.
- As outras sete paletas estão intactas, e as duas novas entram logo depois da
  **Padrão**, antes das demais.

---

## Maker Map 3.4 — Velocidade do zoom pelo scroll

_No ar em maker-map.netlify.app._

Esta atualização inclui os seguintes aprimoramentos e correções de erros:

- **O zoom pelo scroll ficou mais calmo.** Rolar a roda ou passar dois dedos no
  trackpad saltava rápido demais e ia longe demais; agora o passo é metade do
  que era.
- **Novo controle em Configurações** (clique no seu nome, no topo): *Lento ·
  Médio · Rápido*. **Rápido** é exatamente a velocidade de antes, a um clique de
  distância para quem gostava dela; **Lento** é um quarto, para ajuste fino de
  enquadramento. O padrão passa a ser **Médio**.
- **Vale para os dois equipamentos.** O mapa usava duas velocidades diferentes
  por baixo, e a do trackpad era 4,5 vezes maior por unidade de rolagem — por
  isso o zoom parecia descontrolado em notebook e aceitável no mouse. O controle
  mexe nas duas juntas, e também na pinça de dois dedos do trackpad.
- **Correção: a janela de Configurações não corta mais o conteúdo.** Com zoom de
  página alto (125% ou mais) ou janela baixa, ela podia ficar mais alta que a
  tela e esconder o × de fechar em cima e o "Sair da conta" embaixo, sem rolagem
  que os alcançasse. Agora rola, como a janela de Planos já fazia.
- A escolha fica **guardada no seu navegador**, como a largura do painel de
  edição e as opções de exportação. Não entra no projeto salvo: é preferência da
  ferramenta, e um projeto antigo não deve reabrir com a velocidade de scroll da
  época.

---

## Maker Map 3.3 — Baixar a análise de renda em planilha

_No ar em maker-map.netlify.app._

Esta atualização inclui os seguintes aprimoramentos e correções de erros:

- **Novo botão "Baixar planilha (.xlsx)"** no painel do Mapa de renda, logo
  abaixo do gráfico de faixas. Leva tudo o que está no painel: o recorte, os
  totais, a renda média e mediana, a classe, a densidade, os setores, os
  municípios e a distribuição por faixa.
- **Os números saem como números**, não como texto formatado — dá para somar,
  ordenar e gerar gráfico direto no Excel. Milhar, real e percentual são
  formatos aplicados pela planilha sobre o valor cru.
- **Duas abas:** *Resumo*, com o painel inteiro, e *Faixas de renda*, com a
  distribuição numa tabela limpa e uma linha de total que fecha com a base.
- **As premissas vão nas duas abas** — moeda, correção, de quem é a renda e,
  na isócrona, "sem trânsito". Uma planilha é o arquivo mais copiável que
  existe: dela saem células coladas noutra planilha, em e-mail, em slide. Um
  valor em reais que chega ao destino sem o mês da moeda é uma afirmação
  incompleta sobre dinheiro.
- **O aviso de recorte pequeno vai no topo da planilha**, acima dos números.
  Na tela ele aparece no meio da lista porque você rola por tudo; num arquivo,
  alguém pode copiar só um intervalo, e a frase que manda não usar os números
  não pode ficar onde se perde.
- A planilha é gerada **no seu navegador**, sem enviar nada para lugar nenhum,
  como todo o resto do produto.

---

## Maker Map 3.2 — Exportar em mais formatos e tamanhos

_No ar em maker-map.netlify.app._

Esta atualização inclui os seguintes aprimoramentos e correções de erros:

- **O botão Exportar abre uma gaveta** com formato e tamanho, no lugar da
  caixinha que só oferecia PNG em 2×, 3× ou 4×.
- **Três formatos.** **PNG** sem perda nenhuma, para apresentação e impressão;
  **JPEG**, que abre em qualquer programa e pesa uma fração disso; e **WebP**,
  que pesa menos ainda na mesma qualidade. JPEG e WebP ganham um controle de
  qualidade. Se o navegador não souber gravar um dos formatos, ele aparece
  desativado em vez de entregar um arquivo com a extensão errada.
- **Duas formas de escolher o tamanho:** o **múltiplo da tela** de sempre, de
  1× a 4×, ou a **largura exata** em pixels, para quando o destino pede um
  número — com atalhos para 1280, 1920, 2560 e 3840.
- **A gaveta diz quanto vai sair antes de exportar**: as dimensões em pixels,
  os megapixels e a proporção. **E avisa quando o navegador vai limitar o
  pedido** — nenhum navegador desenha um quadro maior que 4.096 px de lado, e
  até aqui pedir 4× numa janela grande entregava bem menos sem avisar.
- A gaveta de exportação **não empurra o mapa** como as outras. Aqui o tamanho
  do mapa é o tamanho do arquivo: empurrá-lo faria a imagem sair mais estreita,
  com outro enquadramento, só porque a gaveta está aberta.
- O aviso depois do download agora diz também **o tamanho do arquivo**, e o
  nome do arquivo traz as dimensões em vez do múltiplo.
- Sua escolha de formato e tamanho **fica guardada** para a próxima exportação.

---

## Maker Map 3.1 — Domicílios por faixa, em número

_No ar em maker-map.netlify.app._

Esta atualização inclui os seguintes aprimoramentos e correções de erros:

- **O gráfico de faixas de renda passa a mostrar o número de domicílios ao lado
  do percentual**, entre parênteses: "38,1% (44.976)". O percentual responde
  "que parte do recorte", o número responde "quantas famílias" — e é o número
  que se fala numa reunião.
- Isso também desfaz uma ambiguidade que o percentual sozinho tinha: **"0,0%"
  podia ser uma faixa vazia ou doze domicílios num recorte de trezentos mil.**
  Agora dá para ver qual dos dois é.
- Quando há domicílios em setores **sem renda informada**, o gráfico passa a
  declarar a sua base logo abaixo — "Base: 117.933 domicílios com renda
  informada". Com percentuais ninguém somava as linhas; com números absolutos
  vai somar, e a soma fecha com essa base, não com o total de domicílios
  ocupados.
- **Correção: a faixa contada no gráfico e a cor pintada no mapa podiam
  discordar.** Em alguns setores, o gráfico contava o domicílio numa faixa e o
  ponto no mapa saía com a cor da faixa seguinte — inclusive na imagem
  exportada. O gráfico é a legenda das cores do mapa, então os dois agora
  decidem a faixa pelo mesmo número.
- **Correção: recorte sem nenhuma renda informada apresentava "R$ 0" e classe
  "E" como se fossem dados.** Acontece de verdade — há um bloco de 244 setores
  e 43.852 domicílios num raio de 3 km em Campinas cuja renda o IBGE não
  divulga. Agora o painel diz que não há renda a apresentar ali, e mantém os
  totais de domicílios e de pessoas, que continuam valendo.

---

## Maker Map 3.0 — Interface reorganizada e legenda de renda na imagem

_No ar em maker-map.netlify.app._

Esta atualização inclui os seguintes aprimoramentos e correções de erros:

### A legenda de renda agora sai na imagem exportada

- **As faixas de renda ganharam legenda dentro do mapa**, com liga/desliga,
  escolha de canto e título próprio — e, ao contrário do gráfico que fica na
  gaveta, **esta caixa sai no PNG exportado**. Era a maior lacuna do produto:
  o trabalho de análise não chegava ao lugar onde o cliente o lê.
- Ela lista **só as faixas que existem no recorte**, para não prometer cores
  que não estão no mapa, e carrega sempre **o mês da moeda e de quem é a
  renda** — um valor em reais numa apresentação, sem essas duas informações,
  é uma afirmação incompleta sobre dinheiro.
- Aparece quando **Pontos** ou o calor de **renda** estão ligados, que são as
  camadas cujas cores ela explica. Se você escolher para ela o mesmo canto da
  legenda da isócrona, as duas se empilham em vez de se sobrepor.
- **A cor padrão das faixas passou de semáforo para tons de âmbar.** O motivo
  não é estético: o produto é uma imagem que vai para slide, papel e projetor,
  e a escala semáforo desaparece em preto e branco e confunde quem tem
  daltonismo vermelho-verde. O semáforo continua a um clique, no mesmo lugar,
  e projetos já salvos com cores escolhidas por você não mudam.

### A gaveta Mapa de renda foi reorganizada

- **A análise agora vem antes dos parâmetros.** Ela ficava uma tela abaixo dos
  controles que a alimentam, e o uso é um laço ajusta→lê→ajusta.
- **O recorte é uma linha só:** Raio ou Isócrona e, ao lado, o parâmetro do
  modo escolhido — os km no raio, os dois tempos na isócrona.
- **Os parâmetros ficam em seções que abrem e fecham**, cada uma mostrando no
  título o que está valendo: "carro · 15/30 min", "set/2026 +31,4% · demais
  1,50× a do responsável", "canto inferior direito". Recolher não esconde
  estado, e o seu arranjo de seções é lembrado na próxima visita.
- **As premissas que mexem no valor em reais** — moeda, correção e de quem é a
  renda — subiram para uma faixa fixa ao lado dos totais, em corpo legível, no
  lugar da antiga linha "Base dos valores".
- **A metodologia virou "Como estes números são calculados"**, a um clique, e
  com o texto *maior* do que era no rodapé. Nenhuma palavra foi removida.
- **Os avisos de margem de borda não mudaram de lugar nem de tamanho.** São os
  únicos textos que aparecem só quando há algo errado e que dizem para não usar
  os números.
- Três linhas economizadas sem perder nada: a classe socioeconômica foi para a
  mesma linha da renda média, as duas linhas de densidade viraram uma, e
  **"domicílios sem renda informada" virou um número** na lista — antes só
  existia a frase que o explicava.

### Mapa, cabeçalho e painel

- **Os totais voltaram para o cabeçalho**: hectares, número de áreas,
  municípios e m². Estavam sendo calculados e descartados.
- **Salvar Projeto foi para o cabeçalho**, ao lado de Meus Projetos.
- **Os botões do canto do mapa foram agrupados por função**: compor o mapa,
  analisar, e sair com a imagem. **A gaveta aberta agora marca o botão dela**,
  e os botões que abrem gaveta pararam de nascer apagados como se estivessem
  desligados.
- **O painel de áreas ganhou tela de abertura**: "Importar KMZ" e a dica de
  Desenhar, em vez de uma caixa vazia sem instrução. O título passou de
  "Municípios" para "Áreas".

### Escolher o centro

- **Um bloco só, nos quatro lugares** onde se escolhe um centro ou uma origem.
  **O campo aceita endereço ou um par de coordenadas colado** ("-23.5505,
  -46.6333" e as variações com vírgula decimal, espaço ou ponto-e-vírgula), as
  coordenadas atuais ficam visíveis numa linha e os campos numéricos ficam a um
  clique em "editar coordenadas".
- **O botão de escolher no mapa fica marcado enquanto espera o seu clique.** O
  cursor de cruz era a única pista, e ela desaparece quando o ponteiro sai do
  mapa — com três centros possíveis, era fácil esquecer qual estava armado.

### Correções

- **O selo de classe socioeconômica saía em cinza sobre o verde** em vez de
  branco, por uma regra de estilo que o alcançava sem querer.
- **Os quatro modos de deslocamento quebravam linha** no segmentado da gaveta
  Mapa de renda ao estreitar a gaveta; a regra que os aperta só valia para o
  segmentado gêmeo da gaveta Isócrona.
- **O texto de letra miúda do produto subiu de 9,5px para 10,5px**, e com ele o
  rodapé onde o programa declara em que moeda estão os valores.
- Saíram os botões "Cancelar"/"Fechar" do pé das gavetas: o × do cabeçalho já
  fecha, e está em todas elas.
- A política de guarda dos cartões saiu do topo do quadro de Novos Negócios
  para um "Como funciona este quadro" — quem abre o quadro todo dia quer o
  resumo.

---

## Maker Map 2.6 — Correção da renda informada por você

_No ar em maker-map.netlify.app._

Esta atualização inclui os seguintes aprimoramentos e correções de erros:

- **Novo campo de percentual ao lado de "corrigir pelo IPCA".** Deixando em
  branco, o índice continua sendo buscado no Banco Central, como antes.
  **Preenchendo, o seu valor é usado e nada é buscado** — é a saída para quando a
  consulta ao Banco Central falha, e também serve para aplicar um índice de sua
  escolha, não necessariamente o IPCA.
- O **rodapé do painel sempre diz qual dos dois está valendo**: ou "Corrigido
  pelo IPCA de jul/2022 a tal mês, série do Banco Central", ou "Corrigido em
  +X% sobre julho/2022 — percentual informado por você". Quem olhar a análise
  sabe de onde veio o número.
- Valor fora da faixa de −50% a 1000% é **recusado com aviso**, em vez de
  corrigido em silêncio, e **vírgula decimal é entendida** (20,7 não vira 20).
  É dinheiro que vai para uma apresentação.
- **O popup do setor censitário parou de mentir sobre a base.** Ele mostra a
  renda já corrigida, mas dizia "jul/2022 · responsável" — valor corrigido
  rotulado como nominal, e estimativa domiciliar rotulada como sendo só do
  responsável. Agora ele usa a mesma linha de base do painel. Esse defeito é
  anterior a esta versão.
- **"Indisponível" deixou de poder mentir.** Havia um caminho em que a série
  chegava perfeita do Banco Central e, se a repintura do painel falhasse por
  qualquer motivo, o aviso virava "indisponível" e a correção não era aplicada —
  culpando o Banco Central por um defeito nosso de interface. O mesmo erro que a
  isócrona já tinha cometido com a legenda.

> A regra de nunca embutir uma tabela de inflação no programa **continua**. A
> diferença é que agora existe um lugar onde **você** informa o índice, de forma
> explícita e declarada no rodapé — o que não é a mesma coisa que o programa
> inventar um.

---

## Maker Map 2.5 — Renda dentro da isócrona

_No ar em maker-map.netlify.app._

Esta atualização inclui os seguintes aprimoramentos e correções de erros:

- **O Mapa de renda deixa de ser só por raio.** Um botão novo, na gaveta,
  troca o recorte da análise entre **Raio** e **Isócrona**. No modo isócrona, o
  perfil de domicílios, renda, classe e faixas passa a ser calculado dentro da
  área que se alcança de verdade pelas estradas — e não dentro de um círculo.
  É a diferença entre "num raio de 10 km" e "a 20 minutos de carro daqui".
- A isócrona do Mapa de renda é **própria dela**, independente da que está no
  botão Isócrona da barra superior — do mesmo jeito que o raio daqui já é
  independente do raio da Edição.
- **Duas faixas de tempo.** A análise responde por uma delas de cada vez: clique
  na linha da faixa para escolher qual (a bolinha ao lado troca a cor). A outra continua desenhada no mapa, para
  comparar — a de 15 e a de 30 minutos lado a lado.
- Cada faixa mostra a **área em km²**, tem cor editável na bolinha, e a faixa
  analisada aparece com traço mais forte no mapa.
- Carro, caminhão, bicicleta ou a pé; origem por coordenadas, endereço ou
  clique no mapa.
- Os **pontos e os mapas de calor** do Censo seguem o recorte escolhido: ligados
  no modo isócrona, desenham os setores de dentro do polígono.
- O painel inteiro passa a falar do recorte certo — onde dizia "raio", agora diz
  "a isócrona de 20 min" quando é esse o caso.

> **A margem de erro foi refeita para polígono.** O aviso de recorte pequeno
> demais existia com uma conta que pressupõe círculo. Num contorno irregular ela
> não significaria nada, então agora a margem vem da área real do polígono e da
> distância ao contorno dele. O aviso continua valendo: recorte pequeno demais
> para a densidade local dá resultado que depende mais do acaso do que dos dados.

> Os tempos continuam **sem considerar trânsito**, como na isócrona da barra
> superior.

---

## Maker Map 2.4.1 — A isócrona voltou a funcionar

_No ar em maker-map.netlify.app._

Esta atualização inclui os seguintes aprimoramentos e correções de erros:

- **A isócrona voltou a funcionar.** O serviço de roteamento que o Maker Map usa
  mudou de endereço: o antigo foi marcado como descontinuado em abril, teve a
  cota cortada a 10% em agosto e foi desligado no fim de setembro. Passamos a
  usar o endereço novo — **a chave é a mesma**, não há nada a refazer. Por
  garantia, se o endereço novo não responder, ele ainda tenta o antigo.
- **A correção pela IPCA voltou a funcionar** para quem via *indisponível*. A
  consulta ao Banco Central passa a sair do servidor do site, e não do seu
  navegador, o que elimina bloqueio de origem e instabilidade da sua rede; se o
  servidor não conseguir, o navegador ainda tenta direto, como antes. O índice
  fica em cache por algumas horas e, quando o Banco Central está fora do ar, o
  site serve a última série **real** já obtida — nunca um índice inventado.
- Se o seu navegador impedir o desenho da legenda da isócrona (uma extensão de
  privacidade basta), **o cálculo continua funcionando**. Antes, essa falha
  derrubava a isócrona inteira e a mensagem culpava a conexão, mandando
  investigar o lugar errado.

---

## Maker Map 2.4 — Legenda da isócrona no mapa

_No ar em maker-map.netlify.app._

Esta atualização inclui os seguintes aprimoramentos e correções de erros:

- **Cada faixa de tempo agora tem a sua cor de verdade.** As faixas vêm
  encaixadas umas dentro das outras, e antes eram pintadas empilhadas — a
  região de 15 minutos aparecia como a soma de todas as camadas por cima dela,
  então a cor no mapa não era a cor da bolinha ao lado da faixa. Agora cada
  faixa é desenhada como um **anel**, e a cor que você vê no mapa é exatamente
  a da legenda.
- **Nova legenda desenhada dentro do mapa**, com a cor e o tempo de cada faixa.
  Escolha o canto (os quatro), ligue e desligue, e troque o título — deixando
  em branco, ele é automático ("Isócrona · carro").
- **Essa legenda sai na imagem exportada.** É a primeira do Maker Map que sai:
  as legendas das gavetas são HTML e nunca apareceram no PNG. Esta é desenhada
  no próprio mapa, na mesma resolução que a imagem acabar tendo — a caixa
  cresce junto com ela, sem borrar.
- Os cantos de cima ficam **por cima do painel de municípios e dos botões**, na
  tela. Nada deixa de funcionar (o clique passa direto) e na imagem exportada a
  questão não existe: painel e botões não entram no PNG.
- A caixa sobe um pouco no rodapé para não cobrir a escala do mapa nem a
  bússola.

---

## Maker Map 2.3 — Isócrona

_No ar em maker-map.netlify.app._

Esta atualização inclui os seguintes aprimoramentos e correções de erros:

- **Nova ferramenta: Isócrona.** Em vez de um círculo, ela desenha a área que
  se alcança de verdade a partir de um ponto dentro de um tempo de
  deslocamento — recortada pelas estradas reais. Botão **Isócrona** na barra
  superior.
- **Quatro modos de deslocamento**: carro, caminhão, bicicleta e a pé.
- **Até quatro faixas de tempo** por cálculo, de 1 a 120 minutos. As faixas são
  aninhadas (a de 15 min fica dentro da de 30) e aparecem em tons de roxo, da
  mais próxima para a mais distante.
- A **origem** é definida por coordenadas, por endereço ou clicando no mapa,
  como nos dois raios que já existiam.
- Cada faixa mostra a **área em km²**, e a **cor de cada faixa pode ser
  trocada** na bolinha ao lado dela — a lista serve de legenda e de editor.
- Cor, preenchimento e legenda da isócrona são ajustáveis, com o mesmo controle
  de texto, tamanho e contorno dos demais rótulos.
- A isócrona **sai na imagem exportada**, porque é desenhada no mapa.
- O cálculo **só acontece quando você clica em Calcular**, não a cada ajuste.
  Se mudar algum parâmetro depois, o painel avisa que o desenho na tela é o
  anterior. Isso é de propósito: cada cálculo é uma consulta a um serviço
  externo, com limite de uso.
- A isócrona **fica salva no projeto**, inclusive o desenho já calculado —
  reabrir um projeto não gasta uma nova consulta.
- Disponível no plano **Pro**.

> **Os tempos não consideram trânsito.** O cálculo usa a malha viária do
> OpenStreetMap com velocidade de via livre, então "30 minutos" é 30 minutos de
> madrugada. Em horário de pico a área real é menor. O painel informa isso.

> A análise de renda do Censo **dentro** da isócrona vem na próxima versão.
> Por enquanto a isócrona desenha, e o Mapa de renda continua trabalhando com
> o raio circular.

---

## Maker Map 2.2.1 — Correção no mapa de calor de densidade

_No ar em maker-map.netlify.app._

Esta atualização inclui os seguintes aprimoramentos e correções de erros:

- O **mapa de calor de densidade** deixava de fora os setores em que o IBGE não
  divulga rendimento, e por isso desenhava menos gente do que o painel contava.
  Em Campinas, num raio de 20 km, o painel somava 671.387 domicílios e o calor
  representava 555.930 — 17% a menos. Agora os dois concordam.
- O erro existia desde que o mapa de calor foi criado, mas quase não aparecia:
  a base antiga de São Paulo enxergava poucos setores sem renda. Com a base nova
  da versão 2.2, ele passou a ser visível.
- Os **pontos** e o **calor de renda** continuam mostrando apenas setores com
  renda informada, como deve ser — não há como colorir por faixa de renda um
  setor que não tem renda.
- O rodapé do painel passou a dizer exatamente onde esses domicílios entram e
  onde ficam de fora, para não haver dúvida depois da correção.

---

## Maker Map 2.2 — Minas Gerais, e São Paulo mais completo

_No ar em maker-map.netlify.app._

Esta atualização inclui os seguintes aprimoramentos e correções de erros:

- **Minas Gerais entrou no Mapa de renda**: 49.924 setores, 853 municípios e
  7,54 milhões de domicílios. Um raio em Belo Horizonte, Uberlândia ou qualquer
  ponto do estado agora responde.
- **São Paulo ficou mais completo.** A base anterior vinha de uma fonte que não
  cobre áreas sem rua mapeada e deixava de fora 10% dos setores — quase um
  milhão de domicílios, a maioria em zona rural. A nova base vem dos polígonos
  oficiais do IBGE e recupera esses setores: de 90.789 para **98.989**, de 15,26
  para **16,24 milhões de domicílios**.
  Na prática, raios que incluem área rural paulista passam a mostrar números
  maiores — e corretos. Vale refazer análises antigas que dependiam disso.
- **Você vai ver mais domicílios "fora do cálculo de renda" em São Paulo.** Quase
  todos os setores recuperados são daqueles que o IBGE não divulga rendimento,
  então eles entram na contagem de domicílios e pessoas mas ficam de fora da
  média de renda — o rodapé do painel passa a informar um número bem maior.
  Em Campinas, num raio de 20 km, vai de 17 para cerca de 115 mil. Não é erro:
  é o mesmo comportamento que Minas e Bahia já tinham; São Paulo é que estava
  fora do padrão por não enxergar esses setores.
- A base cobre agora **São Paulo, Minas Gerais e Bahia**: 179.224 setores. O raio
  continua baixando só os estados que alcança.

---

## Maker Map 2.1 — Bahia no Mapa de renda

_No ar em maker-map.netlify.app._

Esta atualização inclui os seguintes aprimoramentos e correções de erros:

- **A Bahia entrou no Mapa de renda**: 30.311 setores, 417 municípios e 5,09
  milhões de domicílios. Um raio em Salvador, Feira de Santana ou qualquer ponto
  do estado agora responde.
- Os dados do Censo passaram a ser organizados **um arquivo por estado**. O raio
  baixa apenas o estado (ou estados) que ele alcança, então quem trabalha só em
  São Paulo continua baixando o mesmo tanto de antes.
- Um raio que cruza divisa carrega os dois estados automaticamente.
- Se o centro do raio cair fora dos estados disponíveis, o painel passa a dizer
  **quais estão disponíveis**, em vez da mensagem fixa que citava só São Paulo.
- Acrescentar um estado novo passou a ser só acrescentar o arquivo dele, sem
  mexer no programa.

---

## Maker Map 2.0 — Novos Negócios

_No ar em maker-map.netlify.app._

O Maker Map deixa de ser uma tela só. Um **menu à esquerda** abre e fecha, e por
ele você escolhe entre duas áreas de trabalho: o **Mapa**, com tudo que já
existia, e **Novos Negócios**, um quadro para acompanhar as áreas.

Esta atualização inclui os seguintes aprimoramentos e correções de erros:

**Novos Negócios**

- Nova tela em formato de **quadro (kanban)**, com as colunas **Ofertada**,
  **Negociação** e **Contratada**.
- Cada área importada por KMZ ou desenhada no mapa entra como um **cartão**, na
  coluna Ofertada. O cartão mostra o nome, o grupo de origem, a área e a cor que
  a área tem no mapa.
- **Arraste o cartão** entre as colunas para mudar a etapa do negócio.
- Clique no cartão para preencher **valor pedido, contato e observações**, ou
  mudar a etapa por uma lista.
- Cada coluna soma a **quantidade de áreas, os hectares e o valor**; o topo da
  tela traz o total geral.
- Botão **Ver no mapa** no cartão: volta para o Mapa já centralizado naquela
  área.
- **O quadro é guardado sozinho**, a cada mudança, e volta na próxima vez que
  você entrar — sem precisar salvar projeto.
- Disponível no plano **Pro**.

**Novos Negócios e Meus Projetos são coisas separadas**

- **Meus Projetos** guarda os **KMZ e a edição do mapa** — o material da
  apresentação. Continua sendo salvo só quando você manda.
- **Novos Negócios** guarda a **gestão comercial** das áreas, por conta própria e
  automaticamente. Um negócio pode existir sem nenhum projeto salvo.
- Por isso: remover um KMZ do mapa ou usar **Começar do zero** **não apaga** os
  cartões. O cartão apenas deixa de exibir a marca *no mapa*.
- Reimportar o mesmo KMZ não cria cartão repetido.
- Para tirar um negócio do quadro, use **Remover do quadro** na janela do cartão.
- A marca **no mapa** no cartão indica que o KMZ daquela área está aberto no Mapa
  neste momento.

**Planos**

- Nova janela de **Planos**, mostrando os quatro planos e o que cada um inclui.
  Seu plano atual aparece destacado.
- A janela abre pelo botão **Planos**, nas Configurações, ou clicando direto no
  selo do seu plano na barra superior.
- Quando um recurso bloqueado é clicado, a janela de aviso passa a ter um botão
  **Ver planos**.

**Mapa de renda — ajuste dos valores**

- Novo campo **corrigir pelo IPCA**: a renda do Censo, que é de julho de 2022,
  passa a ser atualizada automaticamente até dois meses antes de hoje. O período
  e o percentual acumulado aparecem ao lado. Ligado por padrão.
- Novo campo **demais moradores**: o Censo informa a renda apenas do responsável
  pelo domicílio, e este percentual estima quanto os outros moradores somam a
  ela. O valor base é **50%**, ou seja, renda domiciliar de 1,5× a do
  responsável. Use 0% para ver somente o responsável.
- Os dois ajustes valem para tudo: totais, distribuição por faixa, classe
  socioeconômica e as cores dos pontos e do mapa de calor.
- O painel sempre diz em que moeda os valores estão (“R$ de jun/2026”, por
  exemplo) e lembra que a renda dos demais moradores é uma estimativa sua, não
  um dado do Censo.
- Se não for possível obter o IPCA, o painel avisa e mostra os valores de julho
  de 2022 sem correção, em vez de aplicar um índice qualquer.

**Mapa de renda — camadas no mapa**

- Novo botão **Pontos no mapa**, no Mapa de renda: desenha um ponto por setor
  censitário dentro do raio, colorido pela faixa de renda — do amarelo claro
  (faixas menores) ao marrom escuro (maiores).
- Clicar em um ponto abre os dados daquele setor: domicílios, moradores por
  domicílio e renda média e mediana.
- Novo botão **Mapa de calor**, com duas leituras à escolha:
  - **Renda** — mancha suave nas cores das faixas de renda, mostrando as regiões
    mais e menos ricas dentro do raio.
  - **Densidade** — concentração de domicílios por área, do azul (pouco) ao
    vermelho (muito), mostrando onde está a população.
- Controle de **suavização** para deixar a mancha mais fechada ou mais espalhada,
  já que o ponto certo muda conforme o tamanho do raio e a densidade da região.
- Pontos e mapa de calor podem ficar ligados ao mesmo tempo.
- O gráfico de distribuição por faixa de renda passou a usar as mesmas cores dos
  pontos e do calor de renda, servindo de legenda. No modo densidade aparece a
  escala de cores própria.
- **A cor de cada faixa de renda pode ser trocada**: clique na bolinha ao lado da
  faixa no gráfico e escolha a cor. Vale para os pontos e para o calor de renda,
  e fica salva no projeto.
- Duas escalas prontas: **semáforo** (vermelho na renda baixa, ciano na alta — o
  padrão) e **tons de âmbar** (claro a escuro, a única que continua legível
  impressa em preto e branco e para quem tem daltonismo).
- Setores sem informação de renda não entram nessas camadas, do mesmo jeito que já
  ficavam fora do cálculo da renda.

> As legendas ficam na janela do Mapa de renda e **não** saem na imagem
> exportada. Uma legenda dentro do mapa ainda está por fazer.

---

## Maker Map 1.2 — Perfil de renda dentro do raio

_No ar em maker-map.netlify.app._

Esta atualização inclui os seguintes aprimoramentos e correções de erros:

**Mapa de renda**

- O Mapa de renda ganhou um raio próprio, com centro, distância, cor e legenda
  independentes do raio da Edição. O centro pode ser definido por coordenadas,
  por endereço ou clicando no mapa.
- Esse raio agora mostra o perfil de quem mora dentro dele, com dados do Censo
  Demográfico 2022 do IBGE: domicílios ocupados, pessoas estimadas, moradores
  por domicílio, renda média e mediana do responsável, classe socioeconômica,
  densidade e municípios abrangidos.
- Novo gráfico de distribuição dos domicílios por faixa de renda.
- Os números consideram apenas os setores censitários cujo centro cai dentro do
  raio. Quando o raio é pequeno demais para a densidade da região, um aviso
  informa a margem de erro da borda e recomenda aumentá-lo — em raio muito
  pequeno o resultado depende mais do acaso do que dos dados.
- Os dados do Censo são baixados apenas na primeira vez que o raio é ligado,
  então quem não usa o Mapa de renda não paga esse tempo de carregamento.
- Cobertura: Estado de São Paulo. Um centro fora do estado avisa que não há
  dados disponíveis.

**Legenda do raio (Edição)**

- A legenda que aparece junto ao raio agora pode ser editada: escreva o texto
  que quiser ou deixe em branco para usar o texto automático
  (“Marco Zero · raio 100 km”).
- A legenda ganhou cor, tamanho e contorno próprios, ajustáveis como os demais
  rótulos do mapa.
- A legenda pode ser desligada sem desligar o círculo do raio.

> Nota de numeração: os itens de “Legenda do raio” chegaram a ser preparados
> como 1.1, mas foram publicados junto com o Mapa de renda. A versão 1.1 nunca
> foi ao ar — a próxima depois da 1.0 foi a 1.2. Do mesmo modo, o que estava
> preparado como 1.3 foi publicado junto com Novos Negócios, na 2.0.

---

## Maker Map 1.0 — Primeira versão publicada

_No ar em maker-map.netlify.app._

Numeração aplicada retroativamente a tudo que já estava publicado quando a
convenção foi adotada.

Esta versão inclui:

- **Áreas** — importação de arquivos KMZ/KML e desenho de áreas direto no mapa,
  com painel de municípios mostrando a área em hectares e em m².
- **Edição** — cores por cidade e por área, cores do fundo do mapa, rótulos,
  vias em subníveis com contorno, máscara spotlight, raio e a pilha
  “Sobre a máscara” reordenável arrastando.
- **Cores do mapa** — sete paletas prontas: Padrão, Preto e branco, Mapa antigo,
  Tons de cinza, Zoneamento urbano, Contraste categórico e Dark mode.
- **Projetos** — salvar e reabrir projetos com desenhos, arquivos importados e
  toda a edição.
- **Conta** — cadastro, login e edição dos próprios dados.
- **Planos** — Free, Basic, Pro e Admin, com os recursos indisponíveis marcados
  por um cadeado.
- **Exportação** — imagem PNG em alta resolução (2×, 3× ou 4×).
