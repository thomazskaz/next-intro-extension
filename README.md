# Auto Skip Intro - Extensão de Navegador

🎬 **Pula automaticamente as aberturas de vídeos em plataformas de streaming**

## 🚀 Funcionalidades

- ✅ **Detecção Automática**: Monitora a página a cada segundo procurando por botões de "Pular Intro"
- 🎯 **Multi-plataforma**: Funciona com Netflix, Disney+, Prime Video, YouTube, Globoplay e outras
- ⚡ **Inteligente**: Evita cliques múltiplos com sistema de cooldown
- 🎮 **Controle Fácil**: Interface simples para ativar/desativar
- 🔧 **Compatível**: Funciona com Chrome, Edge e outros navegadores baseados em Chromium

## 📺 Plataformas Suportadas

- **Netflix** - Detecta o botão "Pular abertura"
- **Disney+** - Detecta botões de skip intro
- **Prime Video** - Detecta elementos de pular
- **YouTube** - Detecta botões de pular anúncios
- **Globoplay** - Detecta botões de pular
- **Crunchyroll** - Suporte genérico
- **Hulu** - Suporte genérico
- **HBO Max** - Suporte genérico
- **Apple TV+** - Suporte genérico
- **Outras plataformas** - Detecção genérica por texto e atributos

## 🛠️ Como Instalar

### Método 1: Instalação Manual (Recomendado para desenvolvimento)

1. **Baixe os arquivos** desta extensão
2. **Abra o Chrome/Edge** e vá para `chrome://extensions/` (ou `edge://extensions/`)
3. **Ative o "Modo do desenvolvedor"** no canto superior direito
4. **Clique em "Carregar sem compactação"**
5. **Selecione a pasta** `skip-intro-extension`
6. **Pronto!** A extensão será instalada

### Método 2: Arquivo .crx (Quando disponível)

1. Baixe o arquivo `.crx` da extensão
2. Arraste o arquivo para a página `chrome://extensions/`
3. Confirme a instalação

## 🎮 Como Usar

1. **Instalação Automática**: A extensão funciona automaticamente ao visitar sites suportados
2. **Controle Manual**: Clique no ícone da extensão na barra de ferramentas para ativar/desativar
3. **Console Debug**: Abra o console do navegador (F12) para ver logs da atividade
4. **Comando Manual**: Digite `toggleAutoSkip()` no console para alternar manualmente

## ⚙️ Como Funciona

A extensão usa um **content script** que:

1. **Monitora** a página a cada 1 segundo
2. **Procura** por botões com seletores específicos de cada plataforma
3. **Verifica** se o botão está visível e clicável
4. **Clica** automaticamente quando encontra um botão válido
5. **Aplica cooldown** de 3 segundos para evitar cliques múltiplos

### Seletores Utilizados

#### Netflix

- `[data-uia="player-skip-intro"]`
- `button:contains("Pular abertura")`
- `.button-primary.watch-video--skip-content-button`

#### Disney+

- `[data-testid="skip-intro-button"]`
- `button:contains("Skip Intro")`

#### Prime Video

- `[data-automation-id="skip-intro-button"]`
- `.skipElement`

#### YouTube

- `.ytp-skip-ad-button`
- `.ytp-ad-skip-button-modern`

#### Genérico

- `button:contains("Skip Intro")`
- `button:contains("Pular")`
- `[class*="skip"][class*="intro"]`
- `[aria-label*="skip" i]`

## 🔧 Personalização

### Alterar Intervalo de Verificação

Edite o arquivo `content.js` e modifique:

```javascript
this.checkInterval = 1000; // 1000ms = 1 segundo
```

### Alterar Cooldown

Modifique:

```javascript
this.clickCooldown = 3000; // 3000ms = 3 segundos
```

### Adicionar Nova Plataforma

1. Adicione o domínio no `manifest.json`:

```json
"*://*.novosite.com/*"
```

2. Adicione seletores no `content.js`:

```javascript
novosite: [".botao-pular", '[data-skip="intro"]'];
```

## 🐛 Troubleshooting

### A extensão não está funcionando

1. **Verifique se está ativada**: Clique no ícone da extensão
2. **Recarregue a página**: Pressione F5 na página do streaming
3. **Verifique o console**: Abra F12 e veja se há mensagens da extensão
4. **Teste manualmente**: Digite `toggleAutoSkip()` no console

### Botão não está sendo detectado

1. **Abra o console** (F12)
2. **Procure por logs** começando com "🎬 Auto Skip Intro"
3. **Verifique se o botão tem os atributos** listados nos seletores
4. **Reporte o problema** com detalhes do site e HTML do botão

### Como encontrar novos seletores

1. **Inspecione o botão** (clique direito → Inspecionar)
2. **Copie o seletor CSS** do botão
3. **Adicione ao array** de seletores apropriado
4. **Teste** recarregando a página

## 📁 Estrutura do Projeto

```
skip-intro-extension/
├── manifest.json      # Configurações da extensão
├── content.js         # Script principal que monitora as páginas
├── popup.html         # Interface do popup
├── popup.js           # Lógica do popup
├── icon16.png         # Ícone 16x16 (opcional)
├── icon48.png         # Ícone 48x48 (opcional)
├── icon128.png        # Ícone 128x128 (opcional)
└── README.md          # Este arquivo
```

## 🔒 Privacidade

- ✅ **Não coleta dados pessoais**
- ✅ **Não faz requisições externas**
- ✅ **Funciona localmente no navegador**
- ✅ **Código aberto e auditável**
- ✅ **Apenas acessa páginas de streaming**

## 📝 Licença

Este projeto é de **código aberto** e livre para uso, modificação e distribuição.

## 🤝 Contribuições

Sinta-se à vontade para:

- 🐛 Reportar bugs
- 💡 Sugerir melhorias
- 🆕 Adicionar suporte para novas plataformas
- 🔧 Melhorar o código

## 📞 Suporte

Para reportar problemas ou sugerir melhorias:

1. Descreva o problema detalhadamente
2. Inclua a plataforma (Netflix, Disney+, etc.)
3. Inclua o navegador e versão
4. Se possível, inclua o HTML do botão que não está sendo detectado

---

**🎬 Aproveite seus filmes e séries sem interrupções!**
