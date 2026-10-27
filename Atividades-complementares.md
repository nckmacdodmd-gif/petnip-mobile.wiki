Aqui estão reunidas as atividade realizadas em sala de aula, sob o objetivo de explorar opções de desenvolvimento do aplicativo com uso de IA.

## 📝 Aula 1 - Thumb-Friendly

I. Prompt:

"Atue como um desenvolvedor Full Stack especialista em interfaces Mobile-First e crie a estrutura completa de um projeto PWA (Progressive Web App) em HTML, CSS e JavaScript puro (Vanilla JS) para o app "Petnip", pronto para deploy na Vercel e estruturado para download.

Contexto e Objetivo do App:
- Nome: Petnip
- Proposta: Aplicativo mobile moderno, lúdico e acolhedor focado em adoção responsável e divulgação de animais (cães e gatos).
- Funcionalidade da tela principal: Feed com cards de pets para adoção (foto, nome, idade, badges de porte/temperamento) com botão rápido para favoritar e ver detalhes.

Identidade Visual e Design System Oficial:
- Tipografia (via Google Fonts):
  - Títulos: "Nunito", peso 900 (Black) / Rounded
  - Textos e Subtítulos: "Poppins", peso 400 (Regular) e 600 (Semi-Bold)
  - Logo/Destaque: imagens em anexo
- Paleta de Cores Oficial (utilizar como variáveis CSS no :root):
  - Fundo Suave / Superfícies claras: #F5EDE1 (Off-white / Creme)
  - Cor de Fundo Principal / Identidade: #00995E (Verde Petnip)
  - Roxo Vibrante: #552CB7
  - Rosa / Pink: #FB7DA8
  - Amarelo / Dourado: #FFC567
  - Azul Vivo: #058CD7
  - Coral / Laranja: #FD5A46
  - Texto Escuro / Contraste: #1E293B
- Estética da UI: Cards com cantos bem arredondados (border-radius: 18px), badges coloridas usando a paleta da marca e sombras suaves.

Requisito Obrigatório — 1. Thumb-Friendly Zone (Zona do Polegar):
- A interface deve ser 100% otimizada para navegação confortável com uma única mão.
- Todos os elementos acionáveis principais devem estar na metade inferior da tela:
  - Tab Bar Fixa no Rodapé (Bottom Navigation) com ícones e labels claros: "Feed", "Favoritos" e "Perfil".
  - Floating Action Button (FAB) posicionado no canto inferior direito para "Divulgar Pet" (+ Cadastrar Pet), acessível com o polegar.
  - Botões de ação dos cards (Curtir / Adotar) posicionados na parte inferior dos cards.
  - Alvos de toque (touch targets) com no mínimo 48x48px de área clicável.
 
Estrutura Técnica de Arquivos Requerida:
- index.html: Estrutura semântica mobile-first, importação das fontes Google Fonts (Nunito e Poppins) e meta tags PWA.
- style.css: Estilização completa e responsiva, com variáveis CSS (--green-petnip: #00995E;, --purple: #552CB7;, --coral: #FD5A46;, --cream: #F5EDE1;, etc.) e layout focado na Zona do Polegar.
- app.js: Script com array de pets mockados para renderização dinâmica, interação de favoritar, alternância da navegação inferior e registro do Service Worker.
- manifest.json: Configuração PWA (nome Petnip, theme_color #00995E, background_color #F5EDE1, display standalone).
- sw.js: Service Worker funcional para cache estático e suporte offline básico.

Forneça o código completo e detalhado de cada arquivo, sem omitir partes essenciais."

II. Estrutura de arquivos:

https://docs.google.com/document/d/1t9h8vkXmJ45Em6j6--vSZztHy-mY5B8K/edit?usp=sharing&ouid=113947725193549347672&rtpof=true&sd=true


## 📝 Aula 2 - Skeleton Screens

I. Prompt:

"Atualize o projeto PWA do Petnip implementando o Requisito 2 — Skeleton Screens (Telas Esqueleto) de forma acumulativa com o layout já criado (Zona do Polegar).
 Objetivo da Implementação:
- Substituir qualquer carregador/spinner genérico por Skeleton Screens pulsantes (efeito shimmer) durante o carregamento dos cards de pets.
- Os skeletons devem replicar exatamente a estrutura visual do card do Petnip: placeholder da imagem do animal, linhas simulando o nome, badges de características e botões de ação.
- Simular uma requisição assíncrona (via setTimeout de 1.5s a 2s no JavaScript) para demonstrar a transição suave do estado de Skeleton para o conteúdo real do feed.
 Arquivos a atualizar:
1. style.css: Adicionar as classes de skeleton e a animação de pulso/shimmer compatível com a paleta de cores da marca (#F5EDE1 de fundo, tons suaves para a pulsação).
2. index.html: Incluir a estrutura inicial dos cards de skeleton dentro do container do feed.
3. app.js: Inserir a lógica que carrega os skeletons ao abrir o app e faz a troca suave para os dados reais dos pets após a simulação assíncrona.
Por favor, forneça o código atualizado desses arquivos com foco na implementação do Skeleton Screen."

II. Estrutura de arquivos:

https://docs.google.com/document/d/1FM5HdNiDKo0j4MLbDR7hSvFl3nNnsnSI/edit?usp=sharing&ouid=113947725193549347672&rtpof=true&sd=true


## 📝 Aula 3 - Gestos de Navegação

I. Prompt:

"Atualize o projeto PWA do Petnip implementando Gestos de Navegação (Gestures), dando continuidade à estrutura existente (Zona do Polegar e Skeleton Screens).

Contexto e Adaptação para o Petnip:
- Adicione uma seção de lista de cuidados/tarefas do pet (ex: "Tomar vacina", "Comprar ração", "Passeio", "Dar vermífugo") ou lista de pets salvos/favoritos para adoção.
- Cada item da lista deve conter um botão de lixeira sempre visível.
- Ao clicar no ícone de lixeira, em vez de excluir direto ou abrir um alerta comum, deve abrir/revelar um componente de confirmação com gesto tátil: uma barra de "Swipe to Delete" (arraste para confirmar exclusão).
- O usuário precisa deslizar o indicador da esquerda para a direita até o fim do trilho para confirmar a remoção definitiva do item.

Requisitos Técnicos da Interação:
- Manipulação nativa de eventos de toque em JavaScript puro (`touchstart`, `touchmove`, `touchend`, e compatível com eventos de mouse para teste no desktop: `mousedown`, `mousemove`, `mouseup`).
- Feedback visual suave durante o arraste (a barra preenche conforme desliza e volta para a posição inicial caso o usuário solte antes de atingir o final).
- Transição animada e remoção fluida do item da lista após a confirmação.

Arquivos a Atualizar:
1. `index.html`: Inserir o container da lista de tarefas/cuidados e o modal ou gaveta do slider de "Swipe to Confirm".
2. `style.css`: Estilizar a lista e o componente de slider de confirmação seguindo a paleta oficial (#00995E verde, #FD5A46 coral para a ação destrutiva/lixeira, #F5EDE1 de fundo, tipografia Poppins e Nunito), com área de toque mínima de 48px.
3. `app.js`: Implementar a lógica dos eventos de touch/arraste do swipe, cálculo de distância/porcentagem arrastada e exclusão do item.

Forneça os trechos de código exatos para adicionar aos arquivos existentes do projeto."

II. Estrutura de arquivos:

https://docs.google.com/document/d/1QA6EigwsbZYYps6CQp1JAMxA1hf2EZKh/edit?usp=drive_link&ouid=113947725193549347672&rtpof=true&sd=true

## 📝 Aula 4 - Micro interações progressivas

I. Prompt:

"Atualize o projeto PWA do Petnip implementando Microinterações Progressivas, dando continuidade ao desenvolvimento do app mobile.

Contexto e Adaptação para o Petnip:
- Adicione uma microinteração de alta fidelidade para confirmação de uma ação-chave do app (exemplo: botão "Quero Adotar" / "Candidatar-se à Adoção" ou no formulário do botão FAB "Divulgar Pet").
- Ao clicar no botão, o app não deve apenas trocar de tela friamente: deve disparar um estado de carregamento progressivo e, em seguida, uma microanimação comemorativa de confirmação e sucesso.

Requisitos Técnicos da Animação:
- Utilize a biblioteca de animação Lottie (via CDN `@lottiefiles/lottie-player` ou `lottie-web`) integrada com JavaScript puro.
- A animação de sucesso deve ser contextual ao universo pet/adoção (por exemplo: patinha saltando, coração pulsante ou check comemorativo com confetes nas cores da marca).
- Adicione microinterações táteis nos botões com CSS/JS puro (efeito de compressão suave `active: scale(0.96)`, feedback de ripple ou elevação suave).
- Ação completa:
  1. Clique no botão de confirmação;
  2. Estado intermediário com microinteração de progresso/carregamento;
  3. Exibição fluida da animação Lottie de sucesso acompanhada de mensagem amigável (ex: "Solicitação enviada com amor!");
  4. Retorno suave ao feed ou fechamento automático após 2 segundos.

Identidade Visual a Manter:
- Cores: #00995E (Verde Petnip), #FD5A46 (Coral de destaque), #F5EDE1 (Fundo Creme) e acentos em #FB7DA8 (Rosa) ou #FFC567 (Amarelo).
- Tipografia: Nunito (títulos e feedbacks) e Poppins (textos).
- Ergonomia: Manter o botão de confirmação dentro da Zona do Polegar (metade inferior da tela) com área de toque mínima de 48px.

 Arquivos a Atualizar:
1. `index.html`: Inserir o script CDN do player Lottie e o modal/área de feedback da microinteração.
2. `style.css`: Estilizar o botão com as microinterações de clique e o container da animação Lottie.
3. `app.js`: Implementar o listener de clique, o disparo da animação via JavaScript e o callback de finalização.

Forneça os códigos atualizados prontos para integração no projeto Petnip."

II. Estrutura de arquivos:

https://docs.google.com/document/d/1478-JnPqy9fU7Q0mXG2vqWr6hdoxY_HO/edit?usp=sharing&ouid=113947725193549347672&rtpof=true&sd=true

## 📝 Aula 5 - Login pelo Firebase e Hierarquia Tipográfica

I. Prompt:

"Atualize o projeto PWA do Petnip implementando a atividade A5 — Login pelo Firebase e Hierarquia Tipográfica, mantendo a continuidade do que já foi construído (Zona do Polegar, Skeleton Screens, Gestures e Microinterações).
1. Contexto e Objetivo no Petnip:
- Criar um fluxo de autenticação para o usuário acessar recursos restritos: favoritar pets, cadastrar um animal para adoção (FAB) ou gerenciar o perfil do tutor.
- Implementar autenticação via Firebase Auth (com foco em Login Social do Google e opção de e-mail/senha).
- Estruturar uma tela/modal de login intuitiva, sem fricção, que preserve a sessão do usuário logado e exiba seus dados (foto de perfil, nome e e-mail) na aba "Perfil".
2. Requisito — Hierarquia Tipográfica Escalonável (Design System Petnip):
- Título principal (H1 / Destaque de Boas-Vindas): Fonte "Nunito" Black (peso 900), 24px a 28px, com contraste forte.
- Subtítulos e Labels de Formulário: Fonte "Poppins" Semi-Bold (peso 600), 14px a 16px.
- Corpo de texto, inputs e placeholders: Fonte "Poppins" Regular (peso 400), 14px a 16px para garantir legibilidade perfeita sem zoom automático em dispositivos móveis.
- Textos de rodapé, termos ou links secundários: Fonte "Poppins" Regular, 12px a 13px em tom atenuado (#64748B).
3. Requisito — Autenticação Firebase (Mobile-First):
- Utilizar Firebase SDK (versão modular/compatível via CDN em JavaScript puro).
- Implementar botão destacado de "Entrar com o Google" (One-Tap / Popup Auth) com design seguindo a paleta Petnip (#00995E verde, #F5EDE1 off-white, detalhes em #FFC567 e #FD5A46).
- Implementar listener de estado de autenticação (`onAuthStateChanged`):
  - Se logado: Exibe dados do usuário na aba Perfil e libera o botão de postar novo pet.
  - Se deslogado: Permite visualizar o feed público, mas solicita login ao tentar curtir/cadastrar pet.
  - Opção de "Logout / Sair da Conta" clara e acessível no perfil.
- Manter botões e inputs dentro da Zona do Polegar (metade inferior da tela) com áreas de toque mínimas de 48x48px.
4. Arquivos a Atualizar:
1. `index.html`: Inserir os scripts do Firebase Auth via CDN, a tela/modal de login com a devida hierarquia de títulos/textos (Nunito e Poppins) e a seção de perfil autenticado.
2. `style.css`: Estilização da tela de login, campos de entrada, botão social do Google e regras de hierarquia tipográfica com as variáveis da marca.
3. `app.js`: Configuração do objeto `firebaseConfig` (com placeholders para as chaves), funções de `signInWithPopup`, `signOut`, monitoramento do estado de login e controle de exibição das telas.
Forneça os códigos atualizados e prontos para integração no projeto Petnip, com comentários explicativos de onde colar as credenciais do Firebase."

II. Estrutura de arquivos:

https://docs.google.com/document/d/15QHkBQdHjKYPpQ-hPmrLY_pnvV0sZ11WrA_G---z37g/edit?usp=sharing
