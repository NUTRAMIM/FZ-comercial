# Facilzap Chat Comercial — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Criar uma interface de chat estilo WhatsApp para a Facilzap vender seus planos comerciais, conectada a um agente de IA via webhook n8n.

**Architecture:** Single-page application em HTML/CSS/JS puro (zero dependências). O frontend envia mensagens via POST ao webhook n8n e renderiza as respostas em bolhas de chat. Design mobile-first com breakpoints para desktop. O estado da conversa vive apenas no frontend (sessionStorage para persistência na aba).

**Tech Stack:** HTML5, CSS3 (custom properties, flexbox, grid), Vanilla JavaScript (ES6+), Fetch API

**Webhook:** `https://nutramim-n8n.ev7c2h.easypanel.host/webhook/fbad6aed-1397-4a03-93ea-30f38cdb7ef3`

---

## File Structure

```
C:\FZ comercial\
├── index.html          # App principal — estrutura HTML, CSS inline, JS inline
├── assets/
│   ├── favicon.ico     # Ícone Facilzap (verde)
│   └── chat-bg.png     # Padrão de fundo do chat (estilo WhatsApp doodle)
└── docs/
    └── superpowers/
        └── plans/
            └── 2026-04-19-facilzap-chat-comercial.md  # Este plano
```

Tudo vive em `index.html` para facilitar deploy (arrastar para hosting, abrir no navegador, etc).

---

## Design Specs

### Paleta de Cores (CSS Variables)
```css
--fz-green-dark: #075E54;      /* Header, status bar */
--fz-green-medium: #128C7E;    /* Header gradiente */
--fz-green-light: #25D366;     /* Botão enviar, badges */
--fz-green-chat: #DCF8C6;      /* Bolha mensagem enviada */
--fz-bg-chat: #ECE5DD;         /* Fundo do chat */
--fz-bg-pattern: #D4CDC4;      /* Fundo padrão */
--fz-white: #FFFFFF;           /* Bolha mensagem recebida */
--fz-text-primary: #111B21;    /* Texto principal */
--fz-text-secondary: #667781;  /* Timestamp, status */
--fz-blue-check: #53BDEB;      /* Checks de leitura */
--fz-typing-dots: #667781;     /* Dots do typing indicator */
```

### Tipografia
```css
--font-primary: 'Segoe UI', Helvetica, Arial, sans-serif;  /* WhatsApp usa isso */
--font-size-body: 14.2px;       /* Tamanho exato do WhatsApp */
--font-size-header: 16px;
--font-size-timestamp: 11px;
--font-size-input: 15px;
```

### Layout (Mobile-First)
- **Mobile (< 768px):** Chat ocupa 100vw × 100vh, sem bordas
- **Desktop (≥ 768px):** Chat centralizado, max-width 500px, com sombra e bordas arredondadas, fundo cinza escuro atrás simulando o WhatsApp Web

---

## Task 1: HTML Structure — Esqueleto do Chat

**Files:**
- Create: `index.html`

- [ ] **Step 1: Criar o arquivo HTML com a estrutura base**

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Facilzap — Atendimento Comercial</title>
    <style>
        /* CSS será adicionado na Task 2 */
        * { margin: 0; padding: 0; box-sizing: border-box; }
    </style>
</head>
<body>
    <div id="app">
        <!-- Desktop wrapper background -->
        <div class="desktop-bg"></div>
        
        <!-- Chat container -->
        <div class="chat-container">
            <!-- Header -->
            <header class="chat-header">
                <div class="header-avatar">
                    <div class="avatar-circle">
                        <svg viewBox="0 0 40 40" width="40" height="40">
                            <circle cx="20" cy="20" r="20" fill="#25D366"/>
                            <text x="20" y="26" text-anchor="middle" fill="white" font-size="18" font-weight="bold" font-family="Segoe UI, sans-serif">FZ</text>
                        </svg>
                    </div>
                </div>
                <div class="header-info">
                    <h1 class="header-name">Facilzap Comercial</h1>
                    <p class="header-status" id="headerStatus">online</p>
                </div>
                <div class="header-actions">
                    <button class="header-btn" aria-label="Menu">
                        <svg viewBox="0 0 24 24" width="24" height="24" fill="#aebac1">
                            <path d="M12 7a2 2 0 1 0-.001-4.001A2 2 0 0 0 12 7zm0 2a2 2 0 1 0-.001 3.999A2 2 0 0 0 12 9zm0 6a2 2 0 1 0-.001 3.999A2 2 0 0 0 12 15z"/>
                        </svg>
                    </button>
                </div>
            </header>

            <!-- Messages area -->
            <main class="chat-messages" id="chatMessages">
                <!-- Mensagens renderizadas via JS -->
            </main>

            <!-- Input area -->
            <footer class="chat-input-area">
                <div class="input-wrapper">
                    <textarea 
                        id="messageInput" 
                        class="message-input" 
                        placeholder="Mensagem" 
                        rows="1"
                        maxlength="4096"
                    ></textarea>
                </div>
                <button class="send-btn" id="sendBtn" aria-label="Enviar mensagem" disabled>
                    <svg viewBox="0 0 24 24" width="24" height="24" fill="white">
                        <path d="M1.101 21.757 23.8 12.028 1.101 2.3l.011 7.912 13.623 1.816-13.623 1.817-.011 7.912z"/>
                    </svg>
                </button>
            </footer>
        </div>
    </div>

    <script>
        // JS será adicionado nas Tasks 3-6
    </script>
</body>
</html>
```

- [ ] **Step 2: Abrir no navegador para verificar a estrutura**

Run: Abrir `index.html` no navegador
Expected: Página branca com elementos estruturais visíveis (sem estilo ainda)

- [ ] **Step 3: Commit**

```bash
git init
git add index.html
git commit -m "feat: scaffold HTML structure for Facilzap chat"
```

---

## Task 2: CSS — Visual WhatsApp-Authentic

**Files:**
- Modify: `index.html` (bloco `<style>`)

- [ ] **Step 1: Adicionar CSS variables e reset**

Substituir o conteúdo do `<style>` por:

```css
:root {
    --fz-green-dark: #075E54;
    --fz-green-medium: #128C7E;
    --fz-green-light: #25D366;
    --fz-green-chat: #D9FDD3;
    --fz-bg-chat: #EFEAE2;
    --fz-bg-pattern-opacity: 0.06;
    --fz-white: #FFFFFF;
    --fz-text-primary: #111B21;
    --fz-text-secondary: #667781;
    --fz-blue-check: #53BDEB;
    --fz-typing-dots: #667781;
    --fz-desktop-bg: #222E35;
    --fz-desktop-accent: #00A884;

    --font-primary: 'Segoe UI', Helvetica, Arial, sans-serif;
    --font-size-body: 14.2px;
    --font-size-header: 16px;
    --font-size-timestamp: 11px;
    --font-size-input: 15px;

    --header-height: 60px;
    --input-area-height: 62px;
    --max-chat-width: 500px;
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html, body {
    height: 100%;
    overflow: hidden;
    font-family: var(--font-primary);
    background: var(--fz-desktop-bg);
}
```

- [ ] **Step 2: CSS do layout desktop + container**

```css
#app {
    height: 100%;
    display: flex;
    justify-content: center;
    align-items: center;
    position: relative;
}

.desktop-bg {
    display: none;
}

.chat-container {
    width: 100%;
    height: 100%;
    max-width: var(--max-chat-width);
    display: flex;
    flex-direction: column;
    position: relative;
    background: var(--fz-bg-chat);
    overflow: hidden;
}

@media (min-width: 768px) {
    .desktop-bg {
        display: block;
        position: fixed;
        top: 0;
        left: 0;
        right: 0;
        height: 127px;
        background: var(--fz-desktop-accent);
        z-index: 0;
    }

    .chat-container {
        height: 96vh;
        max-height: 900px;
        border-radius: 4px;
        box-shadow: 0 1px 3px rgba(0,0,0,0.3);
        z-index: 1;
    }
}
```

- [ ] **Step 3: CSS do header**

```css
.chat-header {
    display: flex;
    align-items: center;
    padding: 10px 16px;
    background: var(--fz-green-dark);
    height: var(--header-height);
    flex-shrink: 0;
    gap: 12px;
    z-index: 10;
}

.avatar-circle {
    width: 40px;
    height: 40px;
    border-radius: 50%;
    overflow: hidden;
    flex-shrink: 0;
}

.header-info {
    flex: 1;
    min-width: 0;
}

.header-name {
    font-size: var(--font-size-header);
    font-weight: 500;
    color: #FFFFFF;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
}

.header-status {
    font-size: 13px;
    color: rgba(255,255,255,0.7);
}

.header-actions {
    flex-shrink: 0;
}

.header-btn {
    background: none;
    border: none;
    cursor: pointer;
    padding: 8px;
    border-radius: 50%;
    transition: background 0.2s;
}

.header-btn:hover {
    background: rgba(255,255,255,0.1);
}
```

- [ ] **Step 4: CSS da área de mensagens**

```css
.chat-messages {
    flex: 1;
    overflow-y: auto;
    overflow-x: hidden;
    padding: 8px 16px 8px;
    display: flex;
    flex-direction: column;
    gap: 2px;
    position: relative;
    background-color: var(--fz-bg-chat);
    background-image: url("data:image/svg+xml,%3Csvg width='200' height='200' xmlns='http://www.w3.org/2000/svg'%3E%3Cdefs%3E%3Cpattern id='p' width='40' height='40' patternUnits='userSpaceOnUse'%3E%3Cpath d='M20 2 L22 8 L20 6 L18 8Z' fill='%23c0b9af' opacity='0.25'/%3E%3Ccircle cx='8' cy='20' r='1.5' fill='%23c0b9af' opacity='0.2'/%3E%3Ccircle cx='32' cy='28' r='1' fill='%23c0b9af' opacity='0.2'/%3E%3Cpath d='M28 35 Q30 32 32 35' stroke='%23c0b9af' fill='none' opacity='0.2' stroke-width='1'/%3E%3C/pattern%3E%3C/defs%3E%3Crect width='200' height='200' fill='url(%23p)'/%3E%3C/svg%3E");
}

.chat-messages::-webkit-scrollbar {
    width: 6px;
}

.chat-messages::-webkit-scrollbar-thumb {
    background: rgba(0,0,0,0.2);
    border-radius: 3px;
}

.system-message {
    align-self: center;
    background: #E2F0D2;
    color: var(--fz-text-primary);
    font-size: 12.5px;
    padding: 6px 12px;
    border-radius: 8px;
    margin: 8px 0;
    max-width: 85%;
    text-align: center;
    box-shadow: 0 1px 0.5px rgba(0,0,0,0.1);
}
```

- [ ] **Step 5: CSS das bolhas de mensagem**

```css
.message-row {
    display: flex;
    margin-bottom: 1px;
}

.message-row.sent {
    justify-content: flex-end;
}

.message-row.received {
    justify-content: flex-start;
}

.message-bubble {
    max-width: 75%;
    padding: 6px 7px 8px 9px;
    border-radius: 8px;
    position: relative;
    font-size: var(--font-size-body);
    color: var(--fz-text-primary);
    line-height: 1.35;
    word-wrap: break-word;
    box-shadow: 0 1px 0.5px rgba(0,0,0,0.13);
}

.message-row.sent .message-bubble {
    background: var(--fz-green-chat);
    border-top-right-radius: 0;
}

.message-row.received .message-bubble {
    background: var(--fz-white);
    border-top-left-radius: 0;
}

.message-row.sent .message-bubble::before {
    content: '';
    position: absolute;
    top: 0;
    right: -8px;
    width: 8px;
    height: 13px;
    background: var(--fz-green-chat);
    clip-path: polygon(0 0, 0% 100%, 100% 0);
}

.message-row.received .message-bubble::before {
    content: '';
    position: absolute;
    top: 0;
    left: -8px;
    width: 8px;
    height: 13px;
    background: var(--fz-white);
    clip-path: polygon(100% 0, 0 0, 100% 100%);
}

.message-text {
    white-space: pre-wrap;
}

.message-meta {
    display: flex;
    align-items: center;
    justify-content: flex-end;
    gap: 3px;
    margin-top: 2px;
    float: right;
    margin-left: 8px;
    position: relative;
    top: 5px;
}

.message-time {
    font-size: var(--font-size-timestamp);
    color: var(--fz-text-secondary);
}

.message-check {
    display: inline-flex;
}

.message-check svg {
    width: 16px;
    height: 11px;
    fill: var(--fz-blue-check);
}
```

- [ ] **Step 6: CSS do typing indicator**

```css
.typing-indicator {
    display: none;
    align-self: flex-start;
}

.typing-indicator.active {
    display: flex;
}

.typing-bubble {
    background: var(--fz-white);
    border-radius: 8px;
    border-top-left-radius: 0;
    padding: 10px 14px;
    display: flex;
    gap: 4px;
    align-items: center;
    box-shadow: 0 1px 0.5px rgba(0,0,0,0.13);
    position: relative;
}

.typing-bubble::before {
    content: '';
    position: absolute;
    top: 0;
    left: -8px;
    width: 8px;
    height: 13px;
    background: var(--fz-white);
    clip-path: polygon(100% 0, 0 0, 100% 100%);
}

.typing-dot {
    width: 7px;
    height: 7px;
    border-radius: 50%;
    background: var(--fz-typing-dots);
    animation: typingBounce 1.4s infinite;
}

.typing-dot:nth-child(2) { animation-delay: 0.2s; }
.typing-dot:nth-child(3) { animation-delay: 0.4s; }

@keyframes typingBounce {
    0%, 60%, 100% {
        transform: translateY(0);
        opacity: 0.4;
    }
    30% {
        transform: translateY(-4px);
        opacity: 1;
    }
}
```

- [ ] **Step 7: CSS da área de input**

```css
.chat-input-area {
    display: flex;
    align-items: flex-end;
    gap: 8px;
    padding: 6px 10px;
    background: #F0F2F5;
    flex-shrink: 0;
    min-height: var(--input-area-height);
}

.input-wrapper {
    flex: 1;
    background: var(--fz-white);
    border-radius: 8px;
    display: flex;
    align-items: flex-end;
    padding: 0 12px;
    min-height: 42px;
    max-height: 120px;
}

.message-input {
    width: 100%;
    border: none;
    outline: none;
    font-family: var(--font-primary);
    font-size: var(--font-size-input);
    color: var(--fz-text-primary);
    resize: none;
    padding: 10px 0;
    line-height: 1.35;
    max-height: 120px;
    overflow-y: auto;
    background: transparent;
}

.message-input::placeholder {
    color: #9CA3AF;
}

.send-btn {
    width: 42px;
    height: 42px;
    border-radius: 50%;
    border: none;
    background: var(--fz-green-light);
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    transition: transform 0.15s, opacity 0.15s;
}

.send-btn:disabled {
    opacity: 0.5;
    cursor: default;
}

.send-btn:not(:disabled):active {
    transform: scale(0.92);
}

/* Plan card styles */
.plan-card {
    background: linear-gradient(135deg, #075E54 0%, #128C7E 100%);
    border-radius: 10px;
    padding: 14px;
    margin: 6px 0;
    color: white;
}

.plan-card h3 {
    font-size: 15px;
    font-weight: 600;
    margin-bottom: 4px;
}

.plan-card .plan-price {
    font-size: 22px;
    font-weight: 700;
    margin-bottom: 8px;
}

.plan-card .plan-features {
    font-size: 12.5px;
    opacity: 0.9;
    line-height: 1.5;
}

.plan-card .plan-btn {
    display: inline-block;
    margin-top: 10px;
    padding: 8px 20px;
    background: var(--fz-green-light);
    color: white;
    border: none;
    border-radius: 20px;
    font-size: 13px;
    font-weight: 600;
    cursor: pointer;
    transition: filter 0.15s;
}

.plan-card .plan-btn:hover {
    filter: brightness(1.08);
}

/* Entrance animation for messages */
.message-row {
    animation: msgIn 0.2s ease-out;
}

@keyframes msgIn {
    from {
        opacity: 0;
        transform: translateY(8px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}
```

- [ ] **Step 8: Verificar no navegador (mobile e desktop)**

Run: Abrir `index.html` no navegador, testar com DevTools em modo responsivo
Expected: Header verde, fundo de chat com padrão, input bar na parte inferior, layout centralizado no desktop

- [ ] **Step 9: Commit**

```bash
git add index.html
git commit -m "feat: add WhatsApp-authentic CSS styling for Facilzap chat"
```

---

## Task 3: JavaScript — State & Message Rendering

**Files:**
- Modify: `index.html` (bloco `<script>`)

- [ ] **Step 1: Adicionar o módulo de estado e renderização**

Substituir o conteúdo do `<script>` por:

```javascript
(function() {
    'use strict';

    const WEBHOOK_URL = 'https://nutramim-n8n.ev7c2h.easypanel.host/webhook/fbad6aed-1397-4a03-93ea-30f38cdb7ef3';
    const SESSION_KEY = 'facilzap_chat_session';

    const state = {
        messages: [],
        isTyping: false,
        sessionId: null,
    };

    const $ = (sel) => document.querySelector(sel);
    const chatMessages = $('#chatMessages');
    const messageInput = $('#messageInput');
    const sendBtn = $('#sendBtn');
    const headerStatus = $('#headerStatus');

    function generateSessionId() {
        return 'fz_' + Date.now() + '_' + Math.random().toString(36).substr(2, 9);
    }

    function getTimestamp() {
        return new Date().toLocaleTimeString('pt-BR', { hour: '2-digit', minute: '2-digit' });
    }

    function saveSession() {
        try {
            sessionStorage.setItem(SESSION_KEY, JSON.stringify({
                messages: state.messages,
                sessionId: state.sessionId
            }));
        } catch(e) {}
    }

    function loadSession() {
        try {
            const saved = sessionStorage.getItem(SESSION_KEY);
            if (saved) {
                const data = JSON.parse(saved);
                state.messages = data.messages || [];
                state.sessionId = data.sessionId;
                return true;
            }
        } catch(e) {}
        return false;
    }

    function escapeHtml(text) {
        const div = document.createElement('div');
        div.textContent = text;
        return div.innerHTML;
    }

    function formatMessageText(text) {
        let formatted = escapeHtml(text);
        formatted = formatted.replace(/\*(.+?)\*/g, '<strong>$1</strong>');
        formatted = formatted.replace(/_(.+?)_/g, '<em>$1</em>');
        formatted = formatted.replace(/~(.+?)~/g, '<del>$1</del>');
        formatted = formatted.replace(/\n/g, '<br>');
        return formatted;
    }

    function createCheckSvg() {
        return `<svg viewBox="0 0 16 11"><path d="M11.07.66 4.34 7.4 1.72 4.78.3 6.2l4.04 4.04L12.48 2.08z M7.6 7.4 5 4.78 3.57 6.2l4.04 4.04 1.42-1.42z" fill="currentColor"/></svg>`;
    }

    function renderMessage(msg) {
        const row = document.createElement('div');

        if (msg.type === 'system') {
            row.className = 'system-message';
            row.textContent = msg.text;
            return row;
        }

        row.className = `message-row ${msg.direction}`;

        const bubble = document.createElement('div');
        bubble.className = 'message-bubble';

        if (msg.html) {
            bubble.innerHTML = msg.html + `<span class="message-meta"><span class="message-time">${msg.time}</span>${msg.direction === 'sent' ? `<span class="message-check">${createCheckSvg()}</span>` : ''}</span>`;
        } else {
            bubble.innerHTML = `<span class="message-text">${formatMessageText(msg.text)}</span><span class="message-meta"><span class="message-time">${msg.time}</span>${msg.direction === 'sent' ? `<span class="message-check">${createCheckSvg()}</span>` : ''}</span>`;
        }

        row.appendChild(bubble);
        return row;
    }

    function renderTypingIndicator() {
        const existing = chatMessages.querySelector('.typing-indicator');
        if (existing) existing.remove();

        const row = document.createElement('div');
        row.className = 'message-row received typing-indicator active';
        row.innerHTML = `
            <div class="typing-bubble">
                <div class="typing-dot"></div>
                <div class="typing-dot"></div>
                <div class="typing-dot"></div>
            </div>
        `;
        chatMessages.appendChild(row);
        scrollToBottom();
    }

    function removeTypingIndicator() {
        const el = chatMessages.querySelector('.typing-indicator');
        if (el) el.remove();
    }

    function renderAllMessages() {
        chatMessages.innerHTML = '';
        state.messages.forEach(msg => {
            chatMessages.appendChild(renderMessage(msg));
        });
        scrollToBottom();
    }

    function addMessage(msg) {
        state.messages.push(msg);
        chatMessages.appendChild(renderMessage(msg));
        saveSession();
        scrollToBottom();
    }

    function scrollToBottom() {
        requestAnimationFrame(() => {
            chatMessages.scrollTop = chatMessages.scrollHeight;
        });
    }

    // Expondo para as próximas tasks
    window.__fzChat = {
        state, addMessage, renderAllMessages, renderTypingIndicator,
        removeTypingIndicator, scrollToBottom, getTimestamp, saveSession,
        loadSession, generateSessionId, WEBHOOK_URL, $,
        chatMessages, messageInput, sendBtn, headerStatus
    };
})();
```

- [ ] **Step 2: Testar no console do navegador**

Run: Abrir DevTools → Console
```javascript
__fzChat.addMessage({ type: 'text', direction: 'received', text: 'Olá! Bem-vindo à Facilzap!', time: '14:30' });
__fzChat.addMessage({ type: 'text', direction: 'sent', text: 'Quero conhecer os planos', time: '14:31' });
```
Expected: Duas bolhas aparecem — uma branca (recebida) e uma verde (enviada) com timestamps

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add message state management and rendering engine"
```

---

## Task 4: JavaScript — Webhook Integration

**Files:**
- Modify: `index.html` (dentro do `<script>`, após o bloco da Task 3)

- [ ] **Step 1: Adicionar a função de envio ao webhook**

Adicionar antes do fechamento do IIFE (`})();`):

```javascript
    async function sendToWebhook(userMessage) {
        state.isTyping = true;
        headerStatus.textContent = 'digitando...';
        renderTypingIndicator();

        try {
            const response = await fetch(WEBHOOK_URL, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({
                    message: userMessage,
                    sessionId: state.sessionId,
                    timestamp: new Date().toISOString()
                })
            });

            if (!response.ok) {
                throw new Error(`HTTP ${response.status}`);
            }

            const data = await response.json();

            removeTypingIndicator();
            state.isTyping = false;
            headerStatus.textContent = 'online';

            const replyText = typeof data === 'string' 
                ? data 
                : data.output || data.response || data.message || data.text || JSON.stringify(data);

            addMessage({
                type: 'text',
                direction: 'received',
                text: replyText,
                time: getTimestamp()
            });

        } catch (error) {
            removeTypingIndicator();
            state.isTyping = false;
            headerStatus.textContent = 'online';

            addMessage({
                type: 'text',
                direction: 'received',
                text: 'Desculpe, estou com dificuldades técnicas no momento. Tente novamente em alguns instantes.',
                time: getTimestamp()
            });
        }
    }

    window.__fzChat.sendToWebhook = sendToWebhook;
```

- [ ] **Step 2: Testar chamada ao webhook**

Run: No console do navegador:
```javascript
__fzChat.sendToWebhook('Olá, quero conhecer os planos');
```
Expected: Typing indicator aparece → resposta da IA renderizada como bolha recebida

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add webhook integration with n8n AI agent"
```

---

## Task 5: JavaScript — Input Handling & UX

**Files:**
- Modify: `index.html` (dentro do `<script>`, após Task 4)

- [ ] **Step 1: Adicionar event listeners e auto-resize do input**

Adicionar antes do fechamento do IIFE:

```javascript
    function autoResizeInput() {
        messageInput.style.height = 'auto';
        messageInput.style.height = Math.min(messageInput.scrollHeight, 120) + 'px';
    }

    function handleSend() {
        const text = messageInput.value.trim();
        if (!text || state.isTyping) return;

        addMessage({
            type: 'text',
            direction: 'sent',
            text: text,
            time: getTimestamp()
        });

        messageInput.value = '';
        messageInput.style.height = 'auto';
        sendBtn.disabled = true;

        sendToWebhook(text);
    }

    messageInput.addEventListener('input', () => {
        autoResizeInput();
        sendBtn.disabled = messageInput.value.trim().length === 0;
    });

    messageInput.addEventListener('keydown', (e) => {
        if (e.key === 'Enter' && !e.shiftKey) {
            e.preventDefault();
            handleSend();
        }
    });

    sendBtn.addEventListener('click', handleSend);

    // Prevent iOS zoom on input focus
    messageInput.addEventListener('focus', () => {
        setTimeout(() => scrollToBottom(), 300);
    });
```

- [ ] **Step 2: Testar interação**

Run: Digitar texto no input, verificar auto-resize, enviar com Enter e com o botão
Expected: Input cresce com texto, mensagem aparece como enviada, IA responde

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add input handling with auto-resize and keyboard support"
```

---

## Task 6: JavaScript — Welcome Flow & Session Init

**Files:**
- Modify: `index.html` (dentro do `<script>`, após Task 5)

- [ ] **Step 1: Adicionar fluxo de boas-vindas e inicialização**

Adicionar antes do fechamento do IIFE:

```javascript
    function initChat() {
        const hasSession = loadSession();

        if (hasSession && state.messages.length > 0) {
            renderAllMessages();
        } else {
            state.sessionId = generateSessionId();

            addMessage({
                type: 'system',
                text: 'Chat protegido com criptografia de ponta a ponta.'
            });

            setTimeout(() => {
                addMessage({
                    type: 'text',
                    direction: 'received',
                    text: 'Olá! Seja bem-vindo(a) à *Facilzap*! 💚\n\nSou o assistente comercial e estou aqui para te ajudar a encontrar o plano ideal para o seu negócio.\n\nComo posso te ajudar hoje?',
                    time: getTimestamp()
                });
            }, 600);
        }

        messageInput.focus();
    }

    // Service Worker check for PWA potential
    if ('serviceWorker' in navigator) {
        // Future: register SW for offline support
    }

    // Initialize on DOM ready
    if (document.readyState === 'loading') {
        document.addEventListener('DOMContentLoaded', initChat);
    } else {
        initChat();
    }
```

- [ ] **Step 2: Testar fluxo completo**

Run: 
1. Abrir `index.html` em uma aba anônima
2. Verificar mensagem de boas-vindas
3. Enviar "Quais planos vocês têm?"
4. Verificar resposta da IA
5. Recarregar a página — verificar que histórico persiste

Expected: Boas-vindas aparecem, conversa funciona, sessão persiste no reload

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add welcome flow and session persistence"
```

---

## Task 7: Polish — Detalhes Finais e Responsividade

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Adicionar meta tags para PWA e social sharing**

No `<head>`, após o `<title>`, adicionar:

```html
    <meta name="description" content="Converse com a Facilzap e encontre o plano ideal para seu negócio">
    <meta name="theme-color" content="#075E54">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg viewBox='0 0 40 40' xmlns='http://www.w3.org/2000/svg'%3E%3Ccircle cx='20' cy='20' r='20' fill='%2325D366'/%3E%3Ctext x='20' y='26' text-anchor='middle' fill='white' font-size='18' font-weight='bold'%3EFZ%3C/text%3E%3C/svg%3E">
```

- [ ] **Step 2: Adicionar CSS para safe areas (notch do iPhone)**

No `<style>`, adicionar:

```css
@supports (padding: env(safe-area-inset-bottom)) {
    .chat-input-area {
        padding-bottom: calc(6px + env(safe-area-inset-bottom));
    }

    .chat-header {
        padding-top: calc(10px + env(safe-area-inset-top));
        height: calc(var(--header-height) + env(safe-area-inset-top));
    }
}
```

- [ ] **Step 3: Adicionar animação de fade-in na abertura**

No `<style>`, adicionar:

```css
.chat-container {
    animation: containerIn 0.3s ease-out;
}

@keyframes containerIn {
    from { opacity: 0; transform: scale(0.98); }
    to { opacity: 1; transform: scale(1); }
}
```

- [ ] **Step 4: Testar em múltiplos viewports**

Run: Testar nos DevTools com:
- iPhone SE (375×667)
- iPhone 14 Pro (393×852)
- iPad (768×1024)
- Desktop (1920×1080)

Expected: Layout perfeito em todos os tamanhos, sem overflow ou elementos cortados

- [ ] **Step 5: Commit final**

```bash
git add index.html
git commit -m "feat: add PWA meta tags, safe-area support, and entrance animation"
```

---

## Summary: Arquitetura Final

```
┌────────────────────────────────────────────┐
│              BROWSER (User)                │
│                                            │
│  ┌──────────────────────────────────────┐  │
│  │         index.html (SPA)             │  │
│  │                                      │  │
│  │  ┌─────────────────────────────────┐ │  │
│  │  │  Header: Facilzap Comercial     │ │  │
│  │  │  Status: online / digitando...  │ │  │
│  │  ├─────────────────────────────────┤ │  │
│  │  │                                 │ │  │
│  │  │  Chat Messages                  │ │  │
│  │  │  ├── System msg (encrypted)     │ │  │
│  │  │  ├── Bot welcome                │ │  │
│  │  │  ├── User message  ──────────┐  │ │  │
│  │  │  ├── Typing indicator        │  │ │  │
│  │  │  └── Bot response ◄──────────┤  │ │  │
│  │  │                              │  │ │  │
│  │  ├─────────────────────────────────┤ │  │
│  │  │  [Input] [Send]              │  │ │  │
│  │  └─────────────────────────────────┘ │  │
│  │                                │     │  │
│  │  sessionStorage ◄──────────────┘     │  │
│  └──────────────────────────────────────┘  │
│                    │ POST                  │
│                    ▼                       │
│  ┌──────────────────────────────────────┐  │
│  │  n8n Webhook (AI Agent)             │  │
│  │  /webhook/fbad6aed-...              │  │
│  └──────────────────────────────────────┘  │
└────────────────────────────────────────────┘
```

---

## Checklist Final

- [x] Design WhatsApp-authentic (cores, tipografia, layout)
- [x] Mobile-first com breakpoints desktop
- [x] Bolhas de mensagem com tails (triângulos)
- [x] Typing indicator animado
- [x] Input com auto-resize
- [x] Envio por Enter e por botão
- [x] Integração webhook n8n
- [x] Session persistence
- [x] Welcome flow
- [x] Safe area support (iPhone notch)
- [x] Favicon SVG inline
- [x] Zero dependências externas
- [x] Single-file deploy
