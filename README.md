# Dashboard: Preços de Carros Zero km — Brasil 2026

Um dashboard interativo que analisa a **primeira queda de preços em 6 anos** do mercado automotivo brasileiro, impulsionada pela competição das montadoras chinesas.

## 📊 Dados principais

| Métrica | Valor | Contexto |
|---------|-------|---------|
| **Queda real (preço de transação)** | -3,5% | R$ 157.700 → R$ 152.100 |
| **Queda real (tabela)** | -1,5% | R$ 172.500 → R$ 170.000 |
| **Margem de desconto** | R$ 17.900 | Gap entre tabela oficial e preço final no balcão |
| **Anos de alta** | 6 anos | 2020-2025 (ciclo pós-pandemia) |

## 🎯 O que o dashboard mostra

### 1. KPIs (indicadores-chave)
Quatro números que resumem a história: a queda em transação, a queda em tabela, a margem de desconto e o período de alta anterior.

### 2. Série histórica 2020-2026
Linha que mostra o ciclo completo: encarecimento acelerado entre 2020-2025, seguido da reversão em 2026.

### 3. Comparação tabela vs. transação
Barra que evidencia a **margem real de negociação**: as montadoras deixaram ~R$ 18 mil de margem para os revendedores oferecerem descontos.

### 4. Contexto: o "efeito China"
- **Competição direta:** BYD, GWM, Geely, Omoda ampliaram presença; BYD fabricou 4 milhões de carros em 2025
- **Descontos obrigatórios:** Tradicionais foram forçadas a ampliar campanhas promocionais
- **Dominação de segmentos:** 7 dos 10 elétricos mais vendidos em H1 2026 são chinesas
- **Escala de custos:** Produção em massa + exportação reduzem custo médio por veículo

## 🚀 Como usar

### Local
1. Baixe o arquivo `dashboard-precos-carros-2026.html`
2. Abra no navegador (sem servidor necessário)
3. Use o botão 🌙/☀️ para alternar entre modo claro e escuro
4. Passe o mouse sobre os gráficos para ver valores detalhados

### GitHub Pages (recomendado)
1. Clone este repositório
2. Faça push do arquivo para a branch `main`
3. Ative GitHub Pages nas configurações do repositório
4. O dashboard será servido em `https://seu-usuario.github.io/seu-repo/dashboard-precos-carros-2026.html`

## 📁 Estrutura do projeto

```
.
├── dashboard-precos-carros-2026.html   # Dashboard interativo (arquivo único)
├── README.md                            # Este arquivo
└── data/
    └── precos-historicos.json          # Dados brutos (opcional, para futuras atualizações)
```

## 💾 Dados e fontes

**Fonte:** <cite index="1-1">Consultoria Bright Consulting</cite>

**Período:** Julho 2026 (H1 2026 vs. 2025 deflacionado)

**Metodologia:** 
- Preço deflacionado = ajustado pela inflação oficial (IPCA)
- Preço de transação = valor efetivamente pago na concessionária
- Preço de tabela = sugestão de preço de fábrica

## 🔄 Atualizações futuras

Para adicionar novos dados (próximos trimestres), edite a série histórica dentro do arquivo HTML:

```javascript
data: [131083, 153422, 163968, 168624, 171683, 172538, 170000, NOVO_VALOR],
labels: ['2020', '2021', '2022', '2023', '2024', '2025', '2026', '2026 H2'],
```

## 📱 Responsividade

O dashboard é **mobile-first**:
- ✅ Desktop (1200px): 2 colunas de gráficos
- ✅ Tablet (900px): 1 coluna
- ✅ Mobile (600px): contexto em coluna única

## 🎨 Design

- **Paleta:** Teal (principal), azul (tabela), verde (transação), coral (desconto)
- **Dark mode:** Suportado via toggle no topo direito (preferência persistida em localStorage)
- **Tipografia:** System fonts para máxima compatibilidade
- **Gráficos:** Chart.js 4.4 com modo responsivo

## 🔧 Stack técnico

- **HTML5 semântico** com ARIA labels para acessibilidade
- **CSS3** com CSS variables para tema
- **Chart.js** para visualizações
- **Vanilla JavaScript** (sem frameworks)
- **Sem dependências externas** (CDN only)

## 📄 Licença

Dados públicos, dashboard aberto para reuso. Cite a fonte (Bright Consulting/G1).

## 🤔 Por que isso importa?

<cite index="1-1">Depois de 6 anos de alta contínua de preços iniciada na pandemia (escassez de semicondutores), o mercado automotivo brasileiro finalmente registra uma reversão</cite>. Esse é um **indicador macro importante** porque:

1. **Sinaliza normalização:** Fim da crise de chips
2. **Mede concentração competitiva:** Ascensão de marcas chinesas força repricing
3. **Impacta comportamento do consumidor:** Maior margem de negociação nas concessionárias
4. **Define futuro do setor:** 140+ marcas em competição acirrada

---

**Dúvidas ou sugestões?** Abra uma issue no GitHub ou entre em contato via email.

Atualizado: julho 2026
