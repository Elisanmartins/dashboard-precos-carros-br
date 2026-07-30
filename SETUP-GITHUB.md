# Setup no GitHub: Dashboard de Preços de Carros 2026

Guia passo a passo para versionear e publicar este dashboard no GitHub Pages.

## 📋 Pré-requisitos

- Conta no GitHub (gratuita)
- Git instalado localmente
- Terminal / CMD

## 🚀 Passo 1: Criar o repositório

```bash
# No GitHub web, clique em "New" (Novo repositório)
# Nome sugerido: dashboard-precos-carros-br
# Descrição: "Dashboard interativo sobre preços de carros zero km Brasil 2026"
# Público (para servir via GitHub Pages)
# Inicializar com README? Deixe em branco (vamos usar o nosso)
```

## 📂 Passo 2: Estrutura de arquivos local

Crie a seguinte estrutura no seu computador:

```
dashboard-precos-carros-br/
├── README.md
├── dashboard-precos-carros-2026.html
├── .gitignore
├── index.html (opcional, redireciona para o dashboard)
└── data/
    └── precos-2020-2026.json
```

### Conteúdo do `.gitignore`:

```
# Arquivos do sistema
.DS_Store
Thumbs.db

# IDEs
.vscode/
.idea/
*.swp
*.swo

# Node (se usar npm para build futur)
node_modules/
package-lock.json

# Logs
*.log
```

### Conteúdo do `index.html` (redireciona):

```html
<!DOCTYPE html>
<html>
<head>
  <meta http-equiv="refresh" content="0; url=dashboard-precos-carros-2026.html">
</head>
</html>
```

## 🔧 Passo 3: Clonar e fazer push

```bash
# Clone o repositório vazio
git clone https://github.com/SEU-USUARIO/dashboard-precos-carros-br.git
cd dashboard-precos-carros-br

# Copie os arquivos para a pasta

# Configure git (primeira vez)
git config --global user.name "Seu Nome"
git config --global user.email "seu.email@example.com"

# Adicione os arquivos
git add .

# Faça commit
git commit -m "Init: dashboard preços carros 2026 com dados Bright Consulting"

# Push para main
git push origin main
```

## 🌐 Passo 4: Ativar GitHub Pages

1. Vá até seu repositório no GitHub
2. Clique em **Settings** (⚙️)
3. Vá até a seção **Pages** (sidebar esquerda)
4. Em "Source", selecione **Deploy from a branch**
5. Escolha branch: `main`
6. Escolha pasta: `/ (root)`
7. Clique em **Save**

GitHub Pages levará alguns minutos para fazer build. Seu dashboard estará disponível em:

```
https://seu-usuario.github.io/dashboard-precos-carros-br/
```

Ou, acessando direto:

```
https://seu-usuario.github.io/dashboard-precos-carros-br/dashboard-precos-carros-2026.html
```

## ✏️ Passo 5: Atualizações futuras

Para adicionar dados (próximos trimestres):

```bash
# 1. Edite o JSON e o HTML com novos dados
# 2. Commit local
git add data/precos-2020-2026.json dashboard-precos-carros-2026.html
git commit -m "Update: preços H2 2026 conforme Bright Consulting"

# 3. Push
git push origin main

# 4. GitHub Pages re-fará o deploy automaticamente (~5min)
```

## 📊 Exemplo de mensagem de commit

Siga este padrão para manter o histórico limpo:

```
# Inicial
Init: dashboard preços carros 2026 com série 2020-2026

# Atualizações
Update: dados H2 2026
Fix: dark mode em Safari
Docs: adiciona metodologia de cálculo

# Melhorias
Feat: gráfico de volume de vendas por marca
Refactor: extrai Chart.js config em módulo
```

## 🎨 Personalização (opcional)

### Alterar cores da paleta

No arquivo `dashboard-precos-carros-2026.html`, procure pela seção de CSS e ajuste:

```css
header {
  background: linear-gradient(135deg, #1D9E75 0%, #0F6E56 100%);
  /* Substitua pelas cores que preferir */
}
```

### Adicionar favicon

Adicione uma imagem `favicon.ico` na raiz do repositório e inclua no HTML:

```html
<link rel="icon" type="image/x-icon" href="favicon.ico">
```

### Adicionar analytics

No `<head>` do HTML, adicione:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_ID');
</script>
```

Substitua `GA_ID` pelo seu ID de tracking.

## 🐛 Troubleshooting

### "Página em branco"

- Verifique se o arquivo está em `/dashboard-precos-carros-2026.html` (raiz)
- GitHub Pages leva ~5 min para processar. Aguarde e recarregue (Ctrl+F5)
- Verifique as abas "Actions" e "Pages" nas settings para erros de build

### "Gráficos não aparecem"

- Verifique console (F12) para erros de CDN
- Verifique se tem conexão com internet (Chart.js é via CDN)
- Se offline, download Chart.js e serve localmente

### "Dark mode não persiste"

- localStorage funciona apenas em HTTPS (GitHub Pages é HTTPS, funciona)
- Verifique permissões de cookie no navegador

## 📱 Compartilhamento

Após ativar Pages, compartilhe:

- **Versão curta:** `github.com/seu-usuario/dashboard-precos-carros-br`
- **Link direto:** `seu-usuario.github.io/dashboard-precos-carros-br/`
- **Link técnico:** `seu-usuario.github.io/dashboard-precos-carros-br/dashboard-precos-carros-2026.html`

## 🔄 Fluxo contínuo

```
Dados da Bright Consulting
        ↓
   JSON atualizado
        ↓
   HTML atualizado
        ↓
   git commit + push
        ↓
   GitHub Actions (automático)
        ↓
   GitHub Pages (5 min)
        ↓
   Dashboard live 🚀
```

## 📚 Referências

- [GitHub Pages docs](https://docs.github.com/pt/pages)
- [Git guide](https://git-scm.com/docs)
- [Markdown syntax](https://www.markdownguide.org/)

---

**Dica:** Use o Dashboard como template. Você pode reutilizá-lo para outros tópicos de inteligência de mercado do agro! 🌱

Sucesso no deploy! 🎯
