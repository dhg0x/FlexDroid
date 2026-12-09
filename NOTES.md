Requer root e LSPosed. / Requires root and LSPosed.

**Novidades da 0.52.1**
- Correção: com muitos patches, ou patches que carregam arquivos (imagens, .xml), as mudanças podiam não chegar aos apps: patch ligado não funcionava e patch desligado continuava ativo. Agora os patches são enviados em partes pequenas
- Depois de atualizar: abra o FlexDroid uma vez e reabra o app-alvo

**0.52.0**
- resources.arsc: agora dá para colocar um arquivo .xml no lugar de um recurso. Em drawable e mipmap o "Escolher arquivo…" aceita imagem ou .xml (shape, selector, vector, layer-list…); layout, menu, anim, animator e xml também aceitam um .xml
- O .xml pode ser escrito normalmente (texto): o FlexDroid converte para o formato do Android e avisa na hora se ele cita um recurso que o app não tem. Também aceita o .xml já compilado, tirado de um APK
- Limite: num .xml escrito, palavras de atributos menos comuns podem não ser reconhecidas; nesse caso use o número ou o .xml compilado

**0.51.2**
- Aba Log: botão "Copiar" ao lado de "Limpar" copia o log inteiro; segurando o botão, o log é enviado como texto para outro app

**0.51.1**
- Native: bibliotecas muito grandes (como a libil2cpp.so dos jogos Unity) e bibliotecas sem cabeçalhos de seção agora mostram as funções exportadas, em vez de "0 functions"

**0.51.0**
- Saber se o patch pegou: cada unit que agiu no app mostra "disparou N×" na tela do patch, e a aba Log lista os disparos (precisa de root para ler o log)
- Desfazer: deslizar uma unit apaga na hora e aparece "Desfazer" embaixo por alguns segundos
- Backup de tudo: um arquivo só com os patches, a aparência, as configurações e o perfil da IA (a chave da IA fica de fora). "Importar" restaura
- Native: funções C++ aparecem com o nome legível (Player::getCoins() em vez de _ZN6Player8getCoinsEv), e a busca acha pelos dois
- Assistente IA: a resposta aparece aos poucos, enquanto é escrita
- Assistente IA: botão "Adicionar e testar" na unit proposta, que adiciona, liga o patch e reabre o app

**0.50.1**
- Assistente IA: a lista de modelos agora diz o que é grátis e o que é pago. Seções "Grátis", "Grátis com limite" e "Pagos", cada modelo com a sua etiqueta, e no OpenRouter o preço por milhão de tokens
- No topo da lista, uma frase explica o que a sua chave custa: plano grátis com limite diário, plataforma paga (gasta saldo) ou mista
- Onde há os dois tipos, filtro "Todos / Grátis / Pagos"; ao escolher um modelo pago, o app avisa que ele gasta saldo
- O Menu mostra ao lado do modelo em uso se ele é grátis ou pago

**0.50.0**
- Assistente IA com uma entrada só: cole a chave e pronto. O FlexDroid descobre de qual plataforma ela é e já mostra os modelos daquela chave para escolher
- Plataformas: OpenRouter, Groq, Google Gemini, OpenAI, Anthropic, xAI, Mistral, DeepSeek, Cerebras, NVIDIA, Hugging Face, Together, Fireworks, Perplexity, GitHub Models, Moonshot, Z.AI, OpenCode Zen, Cohere, SambaNova, DeepInfra, Nebius, Hyperbolic, Novita, SiliconFlow, Alibaba, Venice e Chutes
- Qualquer outra plataforma compatível: cole o endereço antes da chave (https://… chave)

**0.49.0**
- Assistente IA: botão "＋" para mandar fotos (até 3 por mensagem), por exemplo um print da tela do app que você quer mudar. Precisa de um modelo que enxerga imagens (os Gemini enxergam)
- Botão "Parar" enquanto a IA trabalha
- Menu → "Refazer última resposta" e "Compartilhar conversa"
- Conversa nova começa com sugestões prontas (premium, anúncios, explicar o patch, verificações de root): toque para enviar

**0.48.1**
- Patches de resources.arsc pegam na hora: o app aberto percebe a mudança em menos de meio segundo (antes até 2 s) e redesenha a tela sozinho, sem precisar sair e voltar
- Menos peso no app com patch de resource: cada leitura de resource agora custa uma consulta só
- Lista do resources.arsc abre muito mais rápido e, da segunda vez em diante, na hora (fica guardada até o app ser atualizado)

**0.48.0**
- Aparência (Dash → Configurações): cor de destaque separada do tema (azul, laranja, roxo, verde, vermelho, rosa, amarelo, ciano, lima ou a do próprio tema), dois temas novos (Oceano e Café) e tamanho do texto (pequeno, normal, grande, maior)
- Assistente IA → Menu → "Histórico": cada patch guarda todas as conversas; toque numa para continuar de onde parou. "Nova conversa" não apaga mais a anterior; "Apagar esta conversa" remove só a que está aberta
- Assistente IA → Menu → "Perfil da IA": dê um nome à IA e diga como ela deve responder (passo a passo, direta, sempre em português…). Vale para todas as conversas

**0.47.1**
- Assistente IA só com modelos grátis: ficaram os provedores com plano gratuito (OpenRouter, Groq, Google Gemini, Cerebras, NVIDIA e Mistral); no OpenRouter só aparecem e só são aceitos os modelos grátis

**0.47.0**
- Assistente IA → Menu → "Conectar provedor": OpenRouter, Groq, Google Gemini, Cerebras, NVIDIA, Mistral, OpenCode Zen, OpenAI, Anthropic, xAI, DeepSeek, Together, Fireworks, Moonshot, Z.AI ou um endereço seu. Cada um com a sua chave; dá para conectar vários e trocar
- Escolha de modelo: a lista vem do próprio provedor, com os grátis primeiro, e dá para buscar ou digitar
- O assistente agora também propõe units de resources.arsc, de funções nativas e com script, e enxerga as units que o patch já tem
- A conversa fica salva por patch ("Nova conversa" no Menu para recomeçar)
- Mais tolerante a falhas: tenta de novo quando o provedor está ocupado e avisa quando o modelo não sabe usar ferramentas

**0.46.0**
- Assistente IA (experimental): no editor de patch, menu ⋮ → "Assistente IA". Converse sobre o app: ele busca classes e métodos nas classes já processadas e propõe units; você toca em "Adicionar ao patch" nas que quiser
- Funciona com a sua própria chave gratuita de OpenRouter, Groq ou Google Gemini (ou qualquer endereço compatível com OpenAI), em "Configurar"

**0.45.3**
- Tela inicial só em lista, no estilo do Flex: saiu o modo de grade com cartões e a opção dele nos Ajustes
- Criar patch: saiu a escolha de cor, e o nome já vem como "<app> Patch" (ex.: "WhatsApp Patch"), para trocar depois se quiser

**0.45.1**
- Correção: em apps que apagam o nome dos recursos (como o WhatsApp, onde tudo aparecia como "(name removed)"), a unit não trocava nada. Agora esses recursos aparecem pelo número (0x7f…) e a troca funciona. Units antigas com "(name removed)" precisam ser apagadas e criadas de novo

**0.45.0**
- resources.arsc: agora entram também layouts, menus, animações, xml, estilos, fontes e arquivos raw
- Apontar para outro recurso do app: digite @tipo/nome (ex.: @layout/outro, @drawable/outro, @string/outro) e o app passa a usar aquele no lugar
- Trocar por arquivo: em imagens (drawable/mipmap), fontes e raw, "Escolher arquivo…" coloca um arquivo seu no lugar (até 256 KB)

**0.44.0**
- resources.arsc sem corte: a lista mostra todos os valores do app (antes parava em 1500)
- Novos tipos: listas (array, um item por linha), plurais (um texto para qualquer quantidade) e imagens (drawable/mipmap trocadas por uma cor)
- Mais caminhos cobertos: a troca agora pega também as leituras "brutas" que as bibliotecas usam (getValue/peekValue) e os tamanhos de layout

**0.43.0**
- Patch em resources.arsc: em "Adicionar units…" apareceu a faixa "Recursos" → resources.arsc, com os textos, flags (bool), números, cores e tamanhos do app; toque em um valor para trocar (experimental)
- O arquivo do app não é alterado: o valor é trocado enquanto o app roda. Desligue e ligue o módulo no LSPosed depois de atualizar

**0.42.1**
- Units: puxar a unit para a esquerda mostra a faixa vermelha "Apagar", igual à lista de patches e ao Flex

**0.42.0**
- Abrir com: ao tocar no .json de um patch (WhatsApp, Telegram, gerenciador de arquivos), o FlexDroid aparece na lista "Abrir com" e importa o patch; ele entra desligado, para você conferir antes de ligar
- Segurança: o FlexDroid não aplica mais patches em si mesmo, e patches contra o próprio FlexDroid não aparecem na nuvem

**0.41.0**
- Nuvem: o mesmo patch pode ser enviado para várias versões do app. Ao publicar um patch que já está na nuvem em outra versão, dá para "Adicionar versão" (fica ao lado da antiga) ou substituir
- Na página do patch aparece "Versão do app … · N versões": toque para escolher a versão; a instalada no seu celular vem marcada
- Nas listas, as versões do mesmo patch viram uma linha só, já abrindo na versão do app que você tem

**0.40.1**
- Correção: a unit ficava empurrada para o lado (cortada, com metade da linha vazia) quando a lista era redesenhada no meio de um deslize, por exemplo depois do ajuste automático de versão

**0.40.0**
- Busca por tipo de retorno: escreva o tipo antes do nome, como "bool getUser", para ver só os métodos que devolvem aquele tipo (bool, int, long, float, double, void, string, object, list, map, set, array)

**0.39.1**
- Alerta "Este parâmetro não pode ser substituído" quando não há o que trocar, como no Flex

**0.39.0**
- Editar substituição no fluxo do Flex: "Tipo" mostra o tipo do valor e "Valor" abre "Escolher valor" (valor personalizado, null, pass-through por último)
- "Escolher tipo" para retornos e argumentos que aceitam qualquer objeto: String, Number, Color ou Date

**0.38.0**
- Seletor de binário no estilo do Flex: faixas "Executável", "Bibliotecas embutidas" e "Bibliotecas do sistema"
- Busca no estilo do Flex: faixa "Classes" e faixa "Métodos", com a classe em cima e o método embaixo

**0.37.1**
- Correção: units em classes do próprio Android (android.*, java.*) não aparecem mais como "não existe nesta versão do app"

**0.37.0**
- Ajuste automático de versão: ao baixar um patch feito em outra versão do app, as units são apontadas sozinhas para os métodos da versão instalada (quando há um único método claramente igual); o mesmo acontece ao abrir um patch depois que o app atualizou
- As units que não deram para achar com segurança continuam marcadas: toque nelas para escolher

**0.36.0**
- Nuvem: limite diário de download subiu de 10 para 100 patches por conta
- Bibliotecas nativas: a lista agora termina com as bibliotecas do sistema (libc, libssl…), como o "System Libraries" do Flex
- Funções nativas: além do valor de retorno, dá para trocar os primeiros argumentos (vazio = deixa passar) e deixar a função rodar com o resultado dela; até 64 funções ao mesmo tempo (experimental)

**0.31.0**
- Dash → Debug: botão "Processar frameworks do app" além de "Processar apps" (lê também as bibliotecas que o app usa)
- Editor: tocar no retorno/argumento abre "Editar substituição" com Tipo e Valor juntos, como no Flex
- Nuvem: limite diário de download subiu de 5 para 10 por conta

**0.30.0**
- Temas: Dash → Ajustes → Tema (azul-marinho, preto AMOLED, grafite, roxo, verde, vinho)
- Bibliotecas nativas (.so): toque em uma função para criar uma unit que a faz devolver um número (experimental; desligue e ligue o módulo no LSPosed depois de atualizar)
- Nuvem: patch aprovado pelo moderador não some por denúncias; cada conta conta uma instalação por versão

**0.28.0**
- Bibliotecas nativas (.so): funções que implementam um método Java aparecem primeiro, marcadas, e abrem a classe para adicionar a unit

**0.26.0**
- Perfil dos usuários: toque no nome do autor de um patch (ou na foto em um comentário) para ver foto, patches e downloads
- Seguir: botão no perfil; a lista fica em Dash → Usuário → Seguindo
- Notificação quando alguém que você segue publica um patch
- Sem root: "reiniciar app" abre a tela do sistema para forçar a parada

**0.25.1**
- Deslize um patch para a esquerda para apagar (com confirmação), como no Flex
- O autor aparece embaixo do nome do patch
- "Adicionar units…" abre primeiro "Selecionar binário": classes do app ou bibliotecas nativas (.so)
- Foto de perfil ao lado de cada comentário
- Nuvem: patch enviado já vale como aprovado; some o "Aguardando moderação", só rejeição aparece

**0.24.0**
- Navegador de classes → menu → "Bibliotecas nativas (.so)": lista as bibliotecas binárias do app e as funções que cada uma exporta (por enquanto só consulta)

**0.23.0**
- Comentários: escrever e responder abrem uma folha própria, com aviso de envio
- Dash → Debug: "Processar apps" relê as classes de um app
- Moderação: patches enviados mostram Aprovado, Rejeitado (com motivo) ou Aguardando moderação

**0.22.0**
- Em alta agora conta os downloads do dia
- Dentro de um app da nuvem, a linha do relógio alterna entre mais baixados e mais recentes
- Dash → Social: canal do FlexDroid no WhatsApp

**0.21.1**
- "+" no topo da aba Patches para criar um patch
- Segure o ícone do app e arraste para mudar a ordem dos patches

**0.21.0**
- Comentários: 👍/👎 com o seu voto destacado, dá para trocar ou retirar; respostas em vários níveis; todo comentário começa com 1 ponto
- Dash → Usuário no formato do Flex: foto de perfil, nome, e-mail, trocar senha e patches enviados

**0.20.0**
- Tema azul-marinho do Flex sempre, mesmo com o celular no modo claro
- Lista de patches: nome do app em cima, patch embaixo, linha mais clara quando ligado
- Editor de patch: "Adicionar units…" como primeira linha e nuvem no topo para publicar
- Valores: seletor de cor (int) e de data (long)

**0.19.0**
- Editor de unit na ordem do Flex: nome da unit, classe alvo, método alvo, valor de retorno e um bloco por argumento
- Cada unit pode ter um título próprio

**0.18.1**
- Updates: a data aparecia um dia antes

**0.18.0**
- Aba Dash no lugar de Log e Ajustes, como no Flex: Social, Updates, Usuário, Ajustes e Debug
- Updates mostra o que mudou em cada versão, com contagem de downloads

**0.17.0**
- Compartilhar um patch da nuvem manda um link que abre o patch no app
- Comentários: responder, ponto positivo e negativo; toque no comentário para ver os botões
- Ajustes: histórico de versões

**0.16.1**
- Comentários: só quem escreveu apaga o próprio comentário, e pode restaurar depois

**0.16.0**
- Aba Nuvem no formato do Flex: Instalados, Recentes, Em alta, Populares e Buscar
- Botão de baixar/atualizar/abrir em cada patch da lista
- Ajustes → conta: "Patches enviados" lista o que você publicou
