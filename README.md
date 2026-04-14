# TI Check — Checklist Matinal

PWA de checklist matinal para equipe de TI.

## Funcionalidades
- Marca itens como **OK** ou **Alerta**
- Progresso visual do dia
- Campo de observação diária
- Exportação do dia em `.txt`
- **Funciona offline** (Service Worker)
- **Instala como app no celular** (PWA)
- Dados salvos localmente (reseta automaticamente no dia seguinte)

---

## Deploy no GitHub Pages

### 1. Criar repositório
- Acesse [github.com](https://github.com) → **New repository**
- Nome sugerido: `ti-checklist`
- Marque como **Public**
- Clique em **Create repository**

### 2. Fazer upload dos arquivos
Faça upload de todos estes arquivos mantendo a estrutura:
```
ti-checklist/
├── index.html
├── manifest.json
├── sw.js
└── icons/
    ├── icon-192.png
    └── icon-512.png
```

### 3. Ativar GitHub Pages
- No repositório → **Settings** → **Pages**
- Source: **Deploy from a branch**
- Branch: `main` → pasta `/root`
- Clique em **Save**

Após alguns minutos, o app estará disponível em:
```
https://SEU_USUARIO.github.io/ti-checklist/
```

> **Importante:** O PWA requer HTTPS para funcionar. O GitHub Pages já fornece isso automaticamente.

---

## Instalar como app no celular

### Android (Chrome)
1. Acesse o link no Chrome
2. Toque no menu (⋮) → **Adicionar à tela inicial**
3. Confirme → o ícone aparece na tela inicial

### iOS (Safari)
1. Acesse o link no Safari
2. Toque em **Compartilhar** (ícone de seta)
3. Toque em **Adicionar à Tela de Início**
4. Confirme → o ícone aparece na tela inicial

---

## Personalização

Para alterar os itens do checklist, edite o array `ITEMS` no `index.html`:

```js
const ITEMS = [
  { id:'cabeada',  emoji:'🔌', title:'Rede Cabeada',        sub:'Switches e patch panels' },
  { id:'wireless', emoji:'📶', title:'Rede Wireless',       sub:'APs e cobertura' },
  // adicione ou remova itens aqui
];
```
