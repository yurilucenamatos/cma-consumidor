# CMA — Direito do Consumidor

Website especializado em Direito do Consumidor para a Carvalho Matos Advocacia.

## 📋 Sobre

Página web de apresentação de serviços jurídicos em direito do consumidor. Construída com o design system premium da CMA, mantendo alinhamento visual com o site principal.

**URL de referência:** Alinhada com `cmadv.co`

## 🎨 Design System

- **Paleta de cores:**
  - Navy: `#04255A` (primário)
  - Laranja: `#D14311` (destaque)
  - Off-white: `#F7F5F2` (fundo)
  - Preto: `#1a1a1a` (texto)

- **Tipografia:**
  - Display: Clash Display (headings)
  - Body: Satoshi (corpo de texto)
  - Ambas via FontShare

- **Componentes:**
  - Header fixo com navegação responsiva
  - Hero section com efeito parallax
  - Cards flutuantes animados
  - Grid de áreas de atuação com hover effect
  - Seção de diferenciais em 3 colunas
  - Formulário de contato com validação
  - Footer com redes sociais
  - WhatsApp floating button

## 🗂️ Estrutura de Arquivos

```
.
├── index.html       # HTML principal
├── style.css        # Estilos CSS (Design System completo)
├── script.js        # Interatividade e animações
└── README.md        # Esta documentação
```

## 🚀 Como Usar

### Instalação

1. Clone ou baixe os arquivos
2. Certifique-se de ter os 4 arquivos na mesma pasta:
   - `index.html`
   - `style.css`
   - `script.js`
   - `README.md`

### Executar Localmente

```bash
# Opção 1: Abrir o arquivo diretamente
open index.html

# Opção 2: Usar um servidor local
python -m http.server 8000
# Acesse http://localhost:8000
```

### Deploy

1. Fazer upload dos 3 arquivos (index.html, style.css, script.js) para seu servidor web
2. Certificar que as fontes do FontShare carregam corretamente (requer internet)
3. Testar responsividade em mobile, tablet e desktop

## 📱 Responsividade

- **Desktop:** Layout grid 2 colunas em hero, 3 colunas em diferenciais
- **Tablet (< 1024px):** Hero single column, diferenciais 2 colunas
- **Mobile (< 768px):** Menu hamburger, hero full width, diferenciais 1 coluna
- **Small (< 480px):** Botões em coluna, WhatsApp button redimensionado

## 🔧 Personalizações Comuns

### Alterar Cores

Editar variáveis CSS em `style.css` (linhas 8-25):

```css
:root {
  --orange: #D14311;
  --black: #04255A;
  /* ... outras cores ... */
}
```

### Alterar Número de WhatsApp

Em `index.html`, procure por `https://wa.me/556199596262` e substitua pelo link correto.

Também em `script.js`, linha ~198:
```javascript
window.open('https://wa.me/556199596262?text=' + waMsg, '_blank');
```

### Adicionar Novas Seções

Seguir o padrão de classes:
- `.section-header` — Heading + label
- `.section-heading` — Título com `<em>` para cor laranja
- `.section-sub` — Subtítulo/descrição

### Modificar Áreas de Atuação

Seção com id `#areas` contém 6 cards. Cada card segue:

```html
<div class="area-card reveal" data-index="01">
  <div class="area-card__icon">🛍️</div>
  <h3 class="area-card__title">Título</h3>
  <p class="area-card__text">Descrição</p>
  <span class="area-card__arrow">→</span>
</div>
```

## 📧 Formulário de Contato

O formulário redireciona para WhatsApp após validação básica:

1. Valida nome, email, mensagem
2. Mostra mensagem de sucesso por 1.5s
3. Abre WhatsApp com mensagem pré-preenchida
4. Limpa formulário após envio

Para integrar com backend/email:
- Editar evento `submit` no `script.js` (linha ~150)
- Usar FormSubmit, EmailJS ou API própria

## ⌨️ Acessibilidade

- Semantic HTML (header, main, section, footer, nav, address)
- ARIA labels em links, buttons, forms
- Focus styles com outline visível
- Contraste de cores WCAG AA compliant
- Keyboard navigation full (tab, enter, esc)
- Mobile menu com aria-expanded/aria-hidden

## 🎬 Animações

- **Scroll reveal:** Elements fade in + slide quando entram na viewport
- **Parallax:** Hero orbs se movem com scroll no desktop
- **Float:** Cards flutuantes no hero com animação contínua
- **Hover:** Area cards viram preto, diferenciais mudam background
- **Wobble:** WhatsApp button anima com rotação suave

Todas as animações usam `cubic-bezier(0.4, 0, 0.2, 1)` para suavidade.

## 📝 SEO

- Meta tags completas (description, keywords, og:)
- Structured HTML hierarchy (h1 → h2 → h3)
- Alt text em SVGs (`aria-hidden="true"` para decorativos)
- Semantic markup (header, nav, section, article, footer)
- Mobile viewport configurado

Para SEO avançado:
- Adicionar Schema.org JSON-LD (LegalService, Attorney)
- Sitemap.xml (se houver múltiplas páginas)
- robots.txt (se necessário)

## 🐛 Troubleshooting

### Fontes não carregam
- Verificar conexão com internet
- FontShare pode ter limitações por domínio
- Fallback: Usando fontes system (`Georgia`, `system-ui`)

### Menu mobile não fecha
- Verificar se JavaScript está carregando
- Confirmar id dos elementos (`#hamburger`, `#mobileMenu`)

### Formulário não funciona
- Validação é client-side
- WhatsApp link requer número internacional válido
- Testar em novo abas/incógnito

### Animações lentas/travadas
- Desabilitar parallax em mobile (já feito)
- Reduzir número de `.reveal` elements
- Testar em browser sem extensões

## 📊 Compatibilidade

- Chrome/Edge: 100%
- Firefox: 100%
- Safari: 100% (com `-webkit-` prefixes)
- Mobile browsers (iOS Safari, Chrome Android): 100%
- IE11: Não suportado (usa CSS Grid, custom properties)

## 🔐 Segurança & Privacidade

- Formulário não armazena dados (redireciona para WhatsApp)
- Link WhatsApp é público (sem token sensível)
- Nenhuma integração com analytics pré-configurada
- Disclaimer no footer sobre relação advogado-cliente

Para LGPD/GDPR compliance:
- Adicionar cookie consent banner
- Implementar privacy policy page
- Usar apenas serviços com DPA assinado

## 🚀 Performance

- CSS/JS inline não minimificados (~50KB total)
- Sem imagens pesadas (usar SVGs)
- Sem tracking scripts de terceiros
- Lazy loading opcional para images

Para otimizar:
- Minificar CSS/JS em produção
- Usar CDN para FontShare
- Gzip compression no servidor

## 📊 Conteúdo — Áreas de Atuação

A página apresenta 6 áreas principais:

1. **Compra de Produtos** — Produto com defeito, descrito errado
2. **Prestação de Serviço** — Serviço não feito direito, cobranças erradas
3. **Bancos e Financeiras** — Juros muito altos, cobranças não autorizadas
4. **Telecomunicações** — Cobranças indevidas, internet fraca
5. **Plano de Saúde** — Negativa injusta, reajuste muito alto
6. **Turismo e Viagens** — Pacote cancelado, hotel não existe

## 📊 Conteúdo — Práticas de Defesa

A página apresenta 6 práticas:

1. **Avaliação de Caso** — Análise do problema, identificação de direitos
2. **Negociação** — Contato com fornecedor para resolver sem processo
3. **Ação Judicial** — Representação em ações na justiça
4. **Reclamação Procon** — Ajuda no registro junto ao Procon
5. **Ação Coletiva** — Proteção de vários consumidores afetados
6. **Orientação** — Dúvidas sobre direitos do consumidor

## 📞 Suporte

Contato: `contato@cmadv.co`
WhatsApp: `https://wa.me/556199596262`

---

**Versão:** 1.0 (Final)  
**Data:** julho 2026  
**Criado por:** CMA Carvalho Matos Advocacia
