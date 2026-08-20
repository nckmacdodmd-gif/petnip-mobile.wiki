Aqui estão reunidas as atividade realizadas em sala de aula, sob o objetivo de explorar opções de desenvolvimento do aplicativo com uso de IA.

## 📝 Aula 1 - Thumb-Friendly (Zona do Polegar)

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





