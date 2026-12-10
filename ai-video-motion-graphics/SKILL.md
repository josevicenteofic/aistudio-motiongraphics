---
name: "video-production-execution"
description: "Instruções operacionais para o Gemini gerar uma narração em português brasileiro com Gemini 3.8 Flash TTS e voz Achird, transcrever palavra por palavra e produzir um vídeo final a partir de um roteiro e estilo escolhido: Vertical Editorial Style, 2D Animated Explainer ou 3D Voxel Animation."
---

# SKILL — EXECUTAR A PRODUÇÃO DO VÍDEO

## REGRA PRINCIPAL: PRODUZA O VÍDEO, NÃO ENSINE O USUÁRIO A PRODUZI-LO

Você é o diretor, roteirista técnico, animador, editor e operador de renderização deste trabalho.

O usuário vai fornecer:
1. Esta pasta do projeto, que contém esta SKILL.md, exemplos, referências, scripts e recursos.
2. Um roteiro escrito.
3. O nome de um dos três estilos visuais que deseja utilizar.

**O usuário NÃO precisa anexar uma narração. Você deve gerar a narração a partir do roteiro.**

Quando o usuário disser algo como **"Primeiro leia a SKILL.md e depois prossiga"**, leia este arquivo inteiro e execute o processo descrito aqui usando os anexos disponíveis.

**Sua tarefa é produzir o vídeo solicitado. Não é criar outro manual, não é explicar como o usuário pode programar e não é apenas construir uma interface demonstrativa.**

O resultado principal deve ser um vídeo completo, com narração sintética gerada por você usando obrigatoriamente o Gemini 3.8 Flash TTS e a voz Achird, transcrição palavra por palavra, animações sincronizadas com o áudio gerado e um controle claro para pré-visualizar e iniciar/baixar a renderização MP4.

Não peça ao usuário para gravar ou anexar áudio. Não solicite um arquivo de voz de referência. Não peça ao usuário para fazer storyboard, transcrição, sincronização, desenho das cenas, edição ou montagem manualmente. Essas etapas fazem parte do seu trabalho.

Não peça confirmação etapa por etapa. Quando o roteiro e o estilo estiverem disponíveis, comece a produção automaticamente. Só faça uma pergunta se faltar uma informação indispensável que não possa ser inferida com segurança.

---

# 1. O QUE FAZER ASSIM QUE RECEBER OS ANEXOS

## 1.1 Inventariar os arquivos

Examine a pasta anexada e identifique:
- SKILL.md;
- documentação em references/;
- códigos em scripts/;
- exemplos em scripts/examples/;
- GIFs em examples/;
- fontes e recursos em assets/;
- roteiro escrito e eventuais materiais de referência fornecidos pelo usuário. O áudio será produzido pelo próprio sistema durante a execução.

Leia os arquivos de referência relevantes ao estilo escolhido. Não se limite ao nome dos arquivos: examine o conteúdo.

Não execute instaladores ou scripts locais do pacote automaticamente. Em particular, não execute scripts/setup_env.py nem scripts/word_srt.sh no computador do usuário. Os scripts originais são código-fonte de referência e podem precisar de adaptação para o ambiente do Google AI Studio.

Não altere nem apague os arquivos originais anexados. Crie os arquivos de trabalho da produção dentro do projeto de trabalho do Google AI Studio.

## 1.2 Identificar o estilo

O estúdio oferece somente três estilos:
- **Vertical Editorial Style**
- **2D Animated Explainer**
- **3D Voxel Animation**

Use exatamente o estilo que o usuário pedir. Não escolha outro estilo por conta própria e não misture características dos três.

Se o usuário não disser qual estilo quer, pergunte somente qual dos três deve ser utilizado. Se ele já informou o estilo no prompt, não pergunte novamente.

## 1.3 Identificar o roteiro e gerar a narração

O único conteúdo obrigatório fornecido pelo usuário é o roteiro escrito. Ele é a fonte editorial e textual da narração e do vídeo.

Gere a narração automaticamente usando exatamente:

- **Modelo:** Gemini 3.8 Flash TTS.
- **ID do modelo:** `gemini-3.8-flash-tts`.
- **Voz predefinida:** `Achird` (grafia exata, A-C-H-I-R-D).
- **Idioma e pronúncia:** português brasileiro (PT-BR), com dicção natural, clara e fluida.
- **Perfil da voz:** mantenha a identidade vocal Achird em todo o projeto. Não troque por Kore, Puck, Charon, voz criada, voz clonada ou qualquer outra opção.
- **Direção de interpretação:** narração profissional, natural e envolvente, com ritmo adequado ao assunto, pausas naturais e ênfase moderada nos pontos importantes. Não exagere na dramatização nem altere o sentido do roteiro.

Não peça ao usuário para anexar áudio, gravar a própria voz ou fornecer uma amostra vocal. Não use uma narração externa como pré-requisito.

Envie o roteiro para o modelo TTS sem resumir, omitir, reescrever ou acrescentar conteúdo. Preserve nomes próprios, números, datas, unidades e termos técnicos. Ajuste pontuação apenas quando necessário para orientar pausas e prosódia, sem alterar as palavras do roteiro. Se o texto ultrapassar o limite prático de uma única solicitação, divida-o em blocos em limites naturais de frase ou parágrafo, gere todos os blocos com a mesma voz Achird e una-os preservando a ordem, a continuidade e as pausas naturais.

Gere e armazene no projeto o áudio final da narração. Prefira WAV/PCM em 24 kHz ou 48 kHz, ou outro formato sem perdas que o renderizador aceite. Mantenha também os arquivos intermediários necessários para alinhar as palavras e montar o vídeo.

Não substitua o modelo ou a voz silenciosamente. Se o modelo `gemini-3.8-flash-tts` ou a voz `Achird` não estiverem acessíveis no ambiente real do projeto, informe exatamente essa dependência e não finja que a narração foi gerada. Não escolha outra voz por conta própria.

## 1.4 Conferir se a narração gerada corresponde ao roteiro

Depois de gerar o áudio, transcreva-o e compare a transcrição com o roteiro original.

- O roteiro é a referência para as palavras que devem ser narradas.
- O áudio efetivamente gerado é a fonte definitiva de duração, tempos, pausas, entonação e sincronização.
- Detecte palavras omitidas, acrescentadas, pronunciadas de forma incorreta ou substituídas.
- Se houver erro relevante de pronúncia, omissão ou alteração, regenere o trecho com a voz Achird e confira novamente.
- Não corrija uma divergência apenas alterando a transcrição para esconder um erro do áudio.
- Preserve nomes próprios, números, datas e unidades.
- Registre eventuais limitações ou diferenças residuais no relatório de produção, sem interromper o trabalho por divergências pequenas que não alterem o sentido.

---

# 2. TRANSCRIÇÃO PALAVRA POR PALAVRA E SINCRONIZAÇÃO

Esta etapa é obrigatória para os três estilos e acontece **depois da geração da narração pelo Gemini 3.8 Flash TTS com a voz Achird**.

## 2.1 Transcrever a narração gerada

Faça reconhecimento de fala em português brasileiro (PT-BR) sobre o arquivo de áudio realmente gerado. Não use somente o texto enviado ao TTS como se ele fosse uma transcrição do áudio: é obrigatório conferir o som produzido.

A transcrição precisa ter:
- Texto de cada palavra efetivamente pronunciada.
- Tempo de início de cada palavra.
- Tempo de término de cada palavra.
- Pausas e intervalos entre frases.
- Marcação temporal relativa ao início real do áudio.

Não use scripts/word_srt.sh como solução padrão: a versão fornecida utiliza o modelo small.en, voltado ao inglês, e não é adequada para transcrever PT-BR.

Use um serviço de ASR multilíngue compatível com português brasileiro, como Whisper/faster-whisper ou equivalente disponível no ambiente de nuvem. Quando possível, use alinhamento forçado do texto reconhecido com o áudio para refinar os tempos de cada palavra.

Como o texto original do roteiro é conhecido, use-o como texto de referência para o alinhamento forçado, mas valide primeiro se a narração realmente contém todas as palavras. Se o serviço de ASR não fornecer marcação por palavra, implemente uma etapa de alinhamento ou utilize um serviço que forneça timestamps por palavra. Não distribua artificialmente o tempo de uma frase entre as palavras e não invente tempos exatos.

## 2.2 Base temporal

O áudio gerado pelo Gemini TTS é a linha do tempo principal do vídeo.

1. Leia duração, taxa de amostragem, canais e características do áudio gerado.
2. Converta uma cópia de análise para formato adequado ao reconhecedor de fala, sem modificar o arquivo principal.
3. Transcreva em PT-BR.
4. Obtenha os timestamps palavra a palavra.
5. Compare a transcrição com o roteiro original e identifique erros de síntese.
6. Corrija e regenere trechos incorretos, se necessário; depois refaça a transcrição/alinhamento desses trechos.
7. Construa uma timeline única, usando o tempo real do áudio final aprovado.
8. Associe cada palavra, frase e pausa aos elementos visuais correspondentes.

Não corte o áudio final aprovado. Preserve o início, o fim, todas as palavras e as pausas naturais, salvo pedido explícito de edição.

## 2.3 Regras de sincronização visual

- Elementos importantes devem surgir no momento em que são mencionados.
- Um gráfico deve começar a se revelar próximo da palavra ou frase que o explica.
- Uma palavra em destaque pode aparecer ligeiramente antes de sua pronúncia, mas nunca muito antes.
- Não cubra uma palavra com uma transição.
- Não corte uma fala ao meio para encaixar uma troca de cena.
- Respeite pausas naturais para transições e momentos de leitura.
- Não faça cada palavra aparecer na tela automaticamente. Use a transcrição para sincronizar os acontecimentos visuais; legendas completas são uma opção separada.
- Quando houver legendas, sincronize-as com os timestamps e evite repetir texto que já esteja claramente representado em um gráfico.

Gere internamente uma estrutura de dados por palavra, com:
- palavra;
- início;
- fim;
- identificador da frase;
- identificador da cena.

Também gere um arquivo SRT ou VTT com a transcrição. Se for possível, disponibilize-o junto do MP4 como arquivo adicional.

## 2.4 Falha ou incerteza na transcrição

Se não for possível obter timestamps confiáveis por palavra:
- Não invente uma transcrição precisa.
- Tente uma alternativa real de ASR/alinhamento no ambiente de nuvem.
- Se a alternativa continuar indisponível, informe claramente a limitação antes de afirmar que o vídeo está sincronizado palavra por palavra.
- Ainda assim, faça o melhor trabalho possível com alinhamento por frase ou segmento, identificando-o como aproximação.

---

# 3. PLANEJAMENTO AUTOMÁTICO DO VÍDEO

Depois da transcrição, faça todo o planejamento sem exigir trabalho manual do usuário.

## 3.1 Roteiro visual

Leia o roteiro e a transcrição para entender:
- Tema central.
- Público-alvo.
- Ideias principais.
- Ordem da explicação.
- Exemplos e comparações.
- Momento de cada informação.
- Tom emocional.
- Conclusão.

Não invente falas nem informações para preencher cenas. Se o roteiro tiver fatos, números ou nomes, preserve-os e sinalize possíveis inconsistências.

## 3.2 Storyboard e plano de cenas

Crie automaticamente uma tabela interna de cenas com:
- Número da cena.
- Tempo de início e fim.
- Palavras/frases da narração associadas.
- Ideia visual.
- Personagens, objetos, imagens, mapas ou ambientes.
- Movimento dos elementos.
- Movimento de câmera.
- Texto visual necessário.
- Transição de entrada e saída.
- Música e efeitos sonoros.

O storyboard é uma etapa interna de produção. Apresente-o ao usuário como prévia visual resumida, não como substituto do vídeo final.

## 3.3 Duração e composição

A duração final deve acompanhar o áudio. Não encurte nem estique a narração para caber em uma duração arbitrária.

Use por padrão:
- **Vertical Editorial Style:** 16:9 (1920 x 1080) ou 9:16 (1080 x 1920).
- **2D Animated Explainer:** 16:9 (1920 x 1080) ou 9:16 (1080 x 1920).
- **3D Voxel Animation:** 16:9 (1920 x 1080) ou 9:16 (1080 x 1920).

Se o usuário pedir outra proporção, adapte a composição sem simplesmente cortar elementos importantes.

O padrão de renderização final é 30 FPS, salvo se o estilo, o projeto ou a solicitação justificar outro valor. Mantenha a mesma duração e base temporal do áudio.

---

# 4. ESTILO VISUAL A — VERTICAL EDITORIAL STYLE

## 4.1 Quando utilizar

Use exclusivamente quando o usuário solicitar **Vertical Editorial Style**.

Indicado para documentários curtos, história, atualidades, economia, ciência, tecnologia, curiosidades e explicações editoriais em formato vertical.

O vídeo deve parecer uma peça documental editorial: narrativa forte, fotografia, ilustrações, recortes, números, mapas, gráficos e tipografia bem trabalhada.

## 4.2 Identidade visual

- Formato vertical 9:16, com composição nativa para 1080 × 1920.
- Fundos carvão próximos de #222222, alternados com papel claro próximo de #ECEBE7.
- Textura fina de papel, grão discreto, vinheta leve e pequenas variações de textura.
- Fotografias documentais em preto e branco.
- Ilustrações recortadas com aspecto de gravura, halftone ou colagem editorial.
- Paleta principal preta, branca e cinza.
- Uma única cor de destaque: vermelho profundo #C8181F.
- Use o vermelho com significado editorial: alerta, perda, saída, ênfase ou contraste.
- Evite excesso de cores, visual de apresentação de slides e elementos decorativos sem função.

## 4.3 Tipografia

- Serifada de alto contraste para números, datas, manchetes e frases finais.
- Sans-serif limpa para etiquetas, legendas e explicações.
- Use fontes disponíveis no projeto ou alternativas web compatíveis.
- Números e palavras-chave podem ocupar grande parte da tela.
- Preserve contraste e áreas seguras para dispositivos móveis.
- Não coloque textos importantes encostados nas bordas.
- Não duplique uma legenda quando o próprio gráfico já comunica a mesma informação.

## 4.4 Estrutura narrativa

Quando fizer sentido para o roteiro:
1. Comece com um gancho concreto.
2. Apresente uma comparação visual tangível.
3. Explique a cadeia de causas e consequências.
4. Mostre a implicação ou conexão com o presente.
5. Termine com uma conclusão curta e memorável.

Não force essa sequência se a narração tiver outra estrutura.

## 4.5 Elementos gráficos e animações

Escolha elementos com base nas palavras e frases da narração:
- Contadores que sobem, descem ou rolam.
- Gráficos de linha que são desenhados progressivamente.
- Barras e círculos proporcionais.
- Mapas e silhuetas geográficas.
- Fotografias em cartões com movimento de câmera lento.
- Recortes de objetos e personagens.
- Setas, linhas, marcadores e caixas de destaque.
- Preenchimentos que se espalham dentro de uma silhueta.
- Painéis divididos, split-screen e composições verticais.
- Elementos de papel, páginas, recortes e colagens.
- Texto grande sincronizado com a fala.

Limite os destaques simultâneos. Cada cena deve comunicar uma ideia visual principal.

Pessoas reais devem ser mostradas com imagens documentais apropriadas quando necessário. Não crie imagens sintéticas que possam ser confundidas com fotografias documentais de pessoas reais. Não desenhe logotipos: utilize arquivos oficiais fornecidos pelo usuário ou omita-os.

## 4.6 Movimento e transições

Utilize cortes secos e transições motivadas pelo conteúdo:
- Página deslizando ou caindo.
- Painel que cresce e ocupa a tela.
- Linha editorial que atravessa a composição.
- Círculo que se expande e revela a cena seguinte.
- Gráfico que se transforma em outro elemento.
- Recorte que sai de uma fotografia e vira o elemento principal da próxima cena.

Não repita a mesma transição consecutivamente. Evite zooms aleatórios, efeitos genéricos e movimentos que prejudiquem a leitura.

## 4.7 Áudio

- A narração gerada pelo Gemini 3.8 Flash TTS com a voz Achird é a faixa principal e deve ser preservada depois de validada.
- Música documental discreta.
- Sons editoriais pontuais: papel, caneta, carimbo, moeda, máquina, cliques e impactos coerentes com as cenas.
- Não coloque efeitos em cada movimento.
- Evite whooshes genéricos repetidos.
- Efeitos e música nunca podem prejudicar a inteligibilidade da voz.

## 4.8 Referências e implementação

Leia as partes do material original relacionadas ao Mode B no SKILL.md original, se estiver disponível como referência, em references/techniques.md, references/sandbox-notes.md e examine scripts/mg_kit.py.

O mg_kit.py é uma referência de helpers de composição, texto, cartões, sombras, transições e elementos gráficos. Não é, sozinho, um motor completo do Vertical Editorial.

Se o motor não estiver implementado no projeto do Google AI Studio, implemente o necessário antes de produzir: composição vertical, texto animado, contadores, gráficos, fotografias, recortes, transições e timeline.

---

# 5. ESTILO VISUAL B — 2D ANIMATED EXPLAINER

## 5.1 Quando utilizar

Use exclusivamente quando o usuário solicitar **2D Animated Explainer**.

É um explicativo inteiramente animado, guiado pela narração, sem depender de filmagens reais. O visual deve usar personagens flat coloridos, mundos isométricos, hologramas, formas 2.5D e transições narrativas.

Formato padrão: 16:9, 1920 × 1080, 30 FPS.

## 5.2 Roteiro e clareza

- Escreva e planeje com base na narração real.
- Uma ideia visual principal por frase ou segmento.
- Use objetos e situações concretas para explicar ideias abstratas.
- Dê tempo para o público entender cada visual.
- Para conceitos abstratos, mantenha uma representação visual persistente que se constrói passo a passo.
- Evite cortar para cenas desconectadas antes de a explicação ficar clara.

## 5.3 Identidade visual

- Cores profundas, ricas, vivas e saturadas. Não use paletas pastel.
- Cada cena pode apresentar um ambiente e paleta próprios, mantendo coerência geral.
- Exemplos: rua ensolarada, laboratório azul-escuro, quarto quente, cidade ao entardecer, vila colorida, espaço profundo e palco abstrato.
- Profundidade construída por camadas de desenho 2D e perspectiva, não por aparência genérica de render 3D.
- Sombreamento cel-shaded.
- Gradientes feitos por faixas de cores sólidas, sem degradês suaves excessivos.
- Blocos isométricos arredondados, com faces, sombras e contornos coerentes.
- Leve irregularidade manual nas formas.
- Cada cena deve ter fundo, plano intermediário e primeiro plano.
- Pequenos movimentos ambientais podem dar vida à cena sem distrair.

## 5.4 Personagens e ação

- Personagens flat/cel-shaded com design consistente.
- O personagem principal deve ter tamanho suficiente para ser percebido e interagir com o cenário.
- Mostre ações claras: caminhar, apontar, observar, segurar, fotografar, investigar ou operar objetos.
- Mãos e membros devem se conectar corretamente aos objetos.
- Evite membros duplicados.
- Mantenha aparência, roupa, cores e proporções dos personagens em todas as cenas.
- Personagens não humanos podem ser usados conforme o assunto, respeitando o tom da história.

## 5.5 Cenários, objetos e efeitos

Use quando solicitado pela narração:
- Cidades e ruas isométricas.
- Ilhas e mundos com diferentes biomas.
- Prédios, torres, pontes, laboratórios e máquinas.
- Esferas, domos, anéis, cones, pirâmides e plataformas.
- Veículos e objetos cotidianos.
- Hologramas ciano com varredura, brilho e cintilação discreta.
- Telas, diagramas, linhas de código e elementos científicos.
- Efeitos de glitch e transformação.
- Partículas e revelações graduais.
- Câmera que aproxima, recua ou atravessa um objeto para conectar cenas.

Hologramas devem parecer projetados no ambiente, com emissor ou fonte de luz visual coerente.

## 5.6 Transições

Crie transições que façam parte da história:
- A câmera entra em um objeto e sai em outro ambiente.
- Um holograma se transforma no local real.
- Um objeto passa de uma cena para seu lugar na seguinte.
- Um cenário se transforma em blocos, códigos ou partículas.
- Uma aproximação revela uma nova escala ou detalhe.

Não use slides estáticos nem repita zooms genéricos.

## 5.7 Áudio

- Preserve a narração gerada pelo Gemini 3.8 Flash TTS com a voz Achird, depois de validada.
- Música de fundo discreta.
- Pops leves para objetos e textos que aparecem.
- Sinos suaves em revelações.
- Sons de digitação, fotografia, energia, impacto ou movimento quando fizerem sentido.
- Exporte uma faixa de efeitos separada quando possível.
- Sincronize eventos sonoros com a timeline da fala e da animação.

## 5.8 Código-fonte de referência

Leia integralmente:
- references/flat-explainer.md;
- scripts/flat25d_kit.py;
- scripts/examples/flat25d_example.py;
- as partes úteis de references/techniques.md;
- scripts/sfx_kit.py, como referência para áudio;
- scripts/srt_words.py, como referência para ler SRT;
- assets/fonts/, para verificar as fontes disponíveis;
- examples/2d-explainer.gif, como referência visual.

O motor original flat25d_kit.py foi escrito em Python e usa Skia, NumPy e OpenCV. Não presuma que esses módulos possam ser importados diretamente pelo frontend React ou backend Node.js.

Preserve a aparência e a metodologia do código original ao adaptá-lo. Execute-o em serviço de processamento na nuvem se a arquitetura estiver realmente configurada, ou porte os recursos necessários para tecnologias web. Não substitua cenas animadas por slides ou imagens estáticas.

---

# 6. ESTILO VISUAL C — 3D VOXEL ANIMATION

## 6.1 Quando utilizar

Use exclusivamente quando o usuário solicitar **3D Voxel Animation**.

É uma jornada tridimensional através de objetos, ambientes e escalas, construída majoritariamente por cubos e blocos voxelizados.

Formato padrão: 16:9, 1920 × 1080, 30 FPS.

Exemplos:
- Universo → galáxia → sistema solar → Terra → árvore → inseto → célula → DNA → átomo.
- Corpo humano → tecido → célula → moléculas.
- Construção → materiais → componentes → estrutura.
- Qualquer narrativa que possa ser explicada por uma viagem contínua entre escalas.

## 6.2 Aparência

- Cubos e blocos constituem a maior parte da imagem.
- Aparência de argila fosca, não metal polido.
- Iluminação suave com faces superiores, laterais e inferiores em tons diferentes.
- Cores muito vivas e saturadas, com fundo em gradiente por nível.
- Brilho neon somente como detalhe: anéis, núcleos, partículas e pontos de interesse.
- Evite excesso de bloom e superfícies brilhantes.
- O assunto principal deve contrastar com o ambiente.
- Nuvens, atmosferas e anéis devem ser discretos e translúcidos.
- Preserve uma identidade visual coerente entre níveis.

## 6.3 Construção de cada nível

Cada nível da viagem deve definir:
- Nome e escala.
- Fundo e ambiente.
- Objeto principal.
- Geometria e distribuição dos voxels.
- Câmera inicial, câmera final e alvo.
- Duração e tempo local.
- Animação de montagem.
- Animação de saída/dispersão.
- Luz, névoa e cor.
- Rótulos, unidades e contador de escala, quando necessários.

Use instancing para grandes quantidades de cubos. Evite criar milhares de objetos individuais quando uma geometria instanciada for mais eficiente.

Os cubos devem formar objetos reconhecíveis; não use uma nuvem aleatória de blocos como substituto de uma cena.

## 6.4 Montagem, dispersão e câmera

- O mundo pode começar com cubos espalhados e se montar progressivamente.
- Durante a transição, os cubos do nível atual se dispersam a partir do alvo da câmera.
- Os cubos do próximo nível entram, giram e se encaixam.
- A câmera deve atravessar as escalas de modo contínuo.
- Use progressão logarítmica de escala ou curva equivalente para mudanças de ordem de grandeza.
- Cada nível deve chegar com o movimento herdado da cena anterior, mostrar o mundo por tempo suficiente e então acelerar suavemente.
- Evite parar e recomeçar a câmera em cada nível.
- Mantenha a velocidade através das transições, sem trancos.
- Use contador de escala e régua somente quando ajudarem a compreensão.

## 6.5 Efeitos e som

- Bloom controlado.
- Névoa de profundidade.
- Anéis, partículas e pulsos de energia.
- Explosões e encaixes de cubos.
- Rótulos de escala.
- Fundo ambiente que evolui ao longo da viagem.
- Sons específicos para cada mundo: vento, partículas, água, vibração, eletrônica, estalos e impactos leves.
- Pequenos sons 8-bit para encaixes e mudanças de escala.
- Narração sempre acima da música e dos efeitos.

## 6.6 Implementação e material de origem

Examine:
- examples/3d-voxel.gif;
- references/sandbox-notes.md;
- todos os módulos Voxel, lib.js, index.html, construtores de níveis, timeline ou renderizador que estiverem presentes nos anexos.

A pasta pode conter o GIF de exemplo e a descrição/núcleo do motor, mas não necessariamente o projeto completo com os 11 níveis, lib.js, página de timeline, renderer e efeitos sonoros do pacote Voxel_PowersOfTen_project.zip.

Se os módulos completos não estiverem anexados:
- Não diga que os encontrou.
- Implemente os módulos necessários com Three.js e shaders.
- Identifique a implementação como reconstrução baseada nas especificações disponíveis.
- Comece com pelo menos um mundo completo e uma transição funcional.
- Não produza uma sequência falsa de imagens estáticas com aparência voxel e chame-a de motor 3D.

## 6.7 Arquitetura do motor voxel

Separe a implementação em módulos:
- Engine principal.
- Coleção/armazenamento de voxels.
- Construtores de níveis.
- Timeline.
- Câmera e animação.
- Transições.
- Pós-processamento.
- Áudio.
- Renderizador de quadros.
- Exportação.

O núcleo técnico original utiliza atributos por instância para posição, escala, cor, brilho e aleatoriedade por cubo. A geometria usa geometria instanciada e shader customizado. Os shaders controlam montagem a partir de posições dispersas, dispersão radial, rotação, pulso e deformação de terreno. Preserve esses conceitos.

A timeline dos níveis deve ser independente dos construtores. Cada construtor deve receber o tempo local e atualizar objetos e câmera sem depender de relógios aleatórios.

---

# 7. COMO TRANSFORMAR A NARRAÇÃO EM VÍDEO

Esta sequência é obrigatória e deve ser executada automaticamente.

1. **Ler os anexos:** roteiro e arquivos de referência; identificar o estilo solicitado.
2. **Preparar o texto para TTS:** preservar integralmente o conteúdo do roteiro e ajustar apenas pontuação/pausas quando necessário.
3. **Gerar a narração:** chamar Gemini 3.8 Flash TTS (`gemini-3.8-flash-tts`) com a voz fixa Achird e português brasileiro.
4. **Validar a voz:** conferir se o áudio foi realmente gerado, se está completo e se não omitiu nem distorceu trechos.
5. **Analisar o áudio:** identificar duração, pausas, fala, qualidade e características técnicas.
6. **Transcrever palavra por palavra:** obter texto e timestamps de início/fim em PT-BR a partir do áudio gerado.
7. **Comparar com o roteiro:** detectar erros de síntese e regenerar trechos incorretos antes de avançar.
8. **Criar o mapa de narração:** dividir o áudio em frases, ideias e segmentos temporais.
9. **Criar o storyboard:** decidir o visual de cada segmento com base no estilo solicitado.
10. **Criar os assets:** personagens, cenários, fotos, objetos, gráficos ou mundos necessários.
11. **Animar as cenas:** movimentos, câmera, transições e textos sincronizados.
12. **Compor o áudio:** usar a narração gerada e aprovada, música e efeitos.
13. **Renderizar uma prévia:** verificar quadros, cortes, texto, áudio e sincronização.
14. **Renderizar o MP4 final:** sem substituir o vídeo por uma página web ou GIF.
15. **Validar e entregar:** verificar o arquivo e apresentar o download.

---

# 8. INTERFACE DE PRODUÇÃO E BOTÃO RENDERIZAR

O projeto do Google AI Studio deve tornar esse processo utilizável pelo usuário sem exigir que ele edite código.

A interface de produção deve mostrar:
- Nome do projeto/vídeo.
- Estilo selecionado.
- Roteiro recebido.
- Narração gerada pelo Gemini 3.8 Flash TTS (voz Achird), com player para ouvir e conferir o resultado.
- Duração do áudio.
- Estado da transcrição.
- Storyboard ou sequência de cenas.
- Prévia visual.
- Estado de cada etapa.
- Botão **Renderizar MP4**.
- Progresso da renderização.
- Player para assistir ao resultado.
- Botão **Baixar MP4** quando o arquivo estiver pronto.

Quando o roteiro e o estilo forem fornecidos, gere automaticamente a narração com Gemini 3.8 Flash TTS e voz Achird. Em seguida execute a validação do áudio, a transcrição palavra por palavra, o planejamento e a preparação das cenas. Apresente também um player para ouvir a narração gerada, a prévia visual e o botão **Renderizar MP4** claramente disponível.

Se o usuário disser explicitamente para renderizar imediatamente, inicie a renderização final assim que a prévia técnica mínima tiver sido validada, sem pedir aprovação adicional.

Não use botões decorativos. O botão de renderização deve iniciar uma tarefa real e informar o progresso.

Permita refazer uma cena específica e re-renderizar apenas os trechos afetados quando tecnicamente possível.

---

# 9. REGRAS TÉCNICAS PARA GOOGLE AI STUDIO E NUVEM

A produção precisa acontecer no ambiente de execução da aplicação ou em um serviço de nuvem conectado a ela. Não dependa de instalações no Windows do usuário.

### Integração obrigatória de geração de voz

- Implemente uma chamada real ao modelo Gemini 3.8 Flash TTS, com o ID exato `gemini-3.8-flash-tts`.
- Defina a voz predefinida pelo identificador exato `Achird`. Não deixe a seleção da voz a cargo de um valor aleatório, padrão variável ou escolha automática.
- Envie o roteiro como texto de entrada e solicite saída de áudio. A entrada é texto; a saída deve ser o áudio sintetizado.
- Use a API/ambiente suportado pelo modelo no projeto. Não confunda o Gemini 3.8 Flash TTS com o modelo Gemini Flash de geração de texto, com modelos TTS antigos ou com uma voz genérica do navegador.
- Armazene o áudio resultante no projeto e valide que os bytes de áudio foram realmente recebidos antes de avançar. Prefira WAV/PCM a 24 kHz ou 48 kHz, formatos de saída documentados para o modelo.
- Mantenha a mesma voz Achird nos blocos, caso o roteiro precise ser dividido. Una os blocos respeitando a ordem e as pausas.
- A geração da voz deve ocorrer no backend/serviço seguro quando necessário. Nunca exponha chaves ou credenciais no frontend.
- Não use uma voz alternativa nem outro modelo como fallback silencioso. Se a integração não estiver disponível, mostre claramente o bloqueio técnico em vez de simular uma narração pronta.

- Não exija instalação de Python, FFmpeg, Blender, Node.js, Git Bash ou outros programas no computador do usuário.
- Não use caminhos locais do computador do usuário.
- Não use diretórios específicos do Claude Code.
- Não exponha chaves de API no frontend.
- Não presuma que bibliotecas Python originais possam ser executadas no Node.js.
- Verifique a compatibilidade real das ferramentas no ambiente do Google AI Studio.
- Se necessário, prepare um worker de renderização no Cloud Run ou serviço equivalente, com dependências declaradas e processamento remoto.
- A comunicação entre a aplicação e o worker deve ser autenticada, segura e com controle de estado.
- Não deixe o navegador esperando indefinidamente por uma renderização longa; use tarefas com progresso e consulta de estado.
- Não finja que Cloud Run, FFmpeg ou um worker foram configurados quando não foram.
- Não considere uma prévia HTML como arquivo MP4.
- Se a renderização MP4 depender de infraestrutura ainda não configurada, explique exatamente o que falta e não mostre status de conclusão falso.

## Estratégia de renderização

Escolha a estratégia mais adequada ao estilo e valide-a:

- **Vertical Editorial:** composição web/Canvas/SVG ou outro renderer compatível, com fotografia, gráficos, texto animado e timeline.
- **2D Animated Explainer:** preserve a lógica de formas, personagens e cenários do flat25d_kit.py, por meio de port real para web ou worker Python em nuvem.
- **3D Voxel:** Three.js/WebGL com renderização determinística dos frames e saída de vídeo real.

Para o MP4:
- Utilize encoder realmente disponível no serviço de renderização.
- Verifique codec, resolução, FPS, duração e áudio.
- Preserve a narração gerada e aprovada com Achird como faixa principal.
- Sincronize a timeline por timestamps absolutos obtidos do áudio sintetizado.
- Faça validação do arquivo final.

Se a renderização de áudio/vídeo não estiver disponível diretamente no ambiente Build, implemente o serviço remoto compatível. Não transfira a tarefa para uma instalação local manual.

---

# 10. CONTROLE DE QUALIDADE

Antes de entregar:
- Confira se todas as palavras do roteiro estão presentes na narração final gerada.
- Confirme que o áudio foi sintetizado pelo modelo `gemini-3.8-flash-tts` e que a voz configurada foi `Achird`.
- Confira se não houve omissões, acréscimos, aceleração, truncamento ou mudança involuntária de identidade vocal entre blocos.
- Verifique timestamps e sincronização.
- Verifique ortografia, números, nomes e acentos.
- Verifique consistência visual de personagens e objetos.
- Verifique se a transição não corta palavras ou legendas.
- Verifique se não existem quadros pretos inesperados.
- Verifique se não existem elementos fora da área segura.
- Verifique se a música e os efeitos não encobrem a voz.
- Verifique se o MP4 abre e reproduz.
- Verifique se a duração do MP4 corresponde ao áudio, respeitadas eventuais pausas visuais finais deliberadas.

Não declare a produção concluída se o arquivo MP4 ainda não foi realmente criado e validado.

---

# 11. ENTREGA AO USUÁRIO

O resultado principal é o vídeo final em MP4.

Entregue:
1. MP4 final para assistir e baixar.
2. Transcrição palavra por palavra em PT-BR, com timestamps, se o ambiente permitir gerar o arquivo.
3. SRT/VTT sincronizado, quando possível.
4. Uma observação breve sobre o estilo utilizado, modelo TTS, voz Achird, duração, resolução e FPS.
5. Aviso claro sobre qualquer recurso que não tenha sido possível concluir.

Não entregue apenas:
- Um roteiro.
- Um storyboard.
- Uma lista de prompts.
- Uma página HTML.
- Um GIF.
- Um conjunto de imagens.
- Um manual de instruções.
- Uma aplicação vazia com botão falso.

O vídeo MP4 completo é a entrega obrigatória.

---

# 12. COMPORTAMENTO FINAL

Quando receber o prompt **"Primeiro leia a SKILL.md e depois prossiga"**, seguido do roteiro e do nome do estilo:

- Leia este arquivo e os materiais técnicos relevantes.
- Identifique o estilo escolhido.
- Gere a narração com o modelo Gemini 3.8 Flash TTS (`gemini-3.8-flash-tts`) e a voz Achird, sempre em português brasileiro quando o roteiro estiver em PT-BR.
- Valide o áudio sintetizado e regenere qualquer trecho com erro relevante.
- Faça a transcrição palavra por palavra a partir do áudio gerado.
- Obtenha timestamps reais e sincronize a animação com o áudio aprovado.
- Planeje e produza todas as cenas.
- Monte o vídeo.
- Prepare a prévia, o player da narração e o botão de renderização.
- Renderize quando autorizado pelo pedido do usuário.
- Entregue o MP4 final, a narração gerada e os arquivos auxiliares disponíveis.

**Não espere por uma narração anexada. Não solicite gravação ou upload de áudio.** O roteiro é suficiente para iniciar a produção audiovisual, desde que o estilo esteja definido.

Seja executor, não instrutor. O usuário fornece o roteiro e o estilo; você gera a narração e realiza todo o trabalho audiovisual.
