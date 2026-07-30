# ✅ Checklist: Lançamento do Dashboard em 10 minutos

## 📋 Antes de começar

- [ ] Conta GitHub criada
- [ ] Git instalado no computador
- [ ] Arquivos baixados:
  - [ ] `dashboard-precos-carros-2026.html`
  - [ ] `README.md`
  - [ ] `data/precos-2020-2026.json`
  - [ ] `SETUP-GITHUB.md` (para referência)

## 🔧 Passo 1: Criar repositório (2 min)

- [ ] Acesse https://github.com/new
- [ ] Nome: `dashboard-precos-carros-br`
- [ ] Descrição: "Dashboard interativo: preços de carros zero km Brasil 2026"
- [ ] **Público** (importante!)
- [ ] Deixe "Initialize repository" desmarcado
- [ ] Clique "Create repository"

## 📂 Passo 2: Preparar arquivos locais (2 min)

```bash
# Abra terminal na pasta que deseja trabalhar
git clone https://github.com/SEU-USUARIO/dashboard-precos-carros-br.git
cd dashboard-precos-carros-br

# Copie os 3 arquivos aqui:
# - dashboard-precos-carros-2026.html
# - README.md
# - data/ (pasta com precos-2020-2026.json)

# Crie .gitignore vazio (opcional)
touch .gitignore
```

## 🚀 Passo 3: Push para GitHub (2 min)

```bash
git add .
git commit -m "Init: dashboard preços carros 2026"
git push origin main
```

## 🌐 Passo 4: Ativar GitHub Pages (3 min)

- [ ] Vá até seu repo no GitHub
- [ ] Clique "Settings" (⚙️)
- [ ] Sidebar esquerda: "Pages"
- [ ] Source: "Deploy from a branch"
- [ ] Branch: `main`
- [ ] Folder: `/ (root)`
- [ ] Salve

## ✨ Passo 5: Pronto! (1 min)

Após ~5 min, seu dashboard estará em:

```
https://seu-usuario.github.io/dashboard-precos-carros-br/dashboard-precos-carros-2026.html
```

Ou acesse direto:

```
https://seu-usuario.github.io/dashboard-precos-carros-br/
```

---

## 🎯 Próximos passos (opcional)

### Compartilhar com vendas/liderança

```
"Novo dashboard de inteligência de mercado: preços de carros zero km Brasil 2026 (primeira queda em 6 anos, com análise do efeito China na competição)

Acesse: seu-usuario.github.io/dashboard-precos-carros-br/"
```

### Adicionar mais dados

Quando chegar H2 2026 ou próximos trimestres:

1. Edite `data/precos-2020-2026.json` (adicione novo trimestre)
2. Edite `dashboard-precos-carros-2026.html` (atualize gráficos)
3. `git add . && git commit -m "Update: dados H2 2026" && git push origin main`
4. Pronto! Dashboard atualiza automaticamente

### Estender para outros mercados

Reutilize este template para:
- Preços de máquinas agrícolas
- Preços de insumos
- Índices de mercado do agro
- Comparativas competitivas

---

## 🆘 Troubleshooting rápido

| Problema | Solução |
|----------|---------|
| Página em branco | Aguarde 5-10 min, recarregue (Ctrl+F5) |
| Gráficos vazios | Verifique internet (Chart.js é CDN) |
| "Main branch not found" | Certifique-se de fazer `git push origin main` |
| Dark mode não funciona | Funciona em HTTPS (Pages é HTTPS) ✓ |

---

**Timing esperado:** 10-15 minutos (incluindo espera de deploy)

**Resultado:** Dashboard profissional, versionado, pronto para compartilhar com stakeholders

**Próxima iteração:** Atualize dados a cada semestre novo de inteligência de mercado 📊
