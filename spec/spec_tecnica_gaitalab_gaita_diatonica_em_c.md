# SPEC Técnica: GaitaLab — Roteiro de Gaita Diatônica (C)

> **Objetivo:** Este documento serve como um prompt-mestre / especificação técnica completa para recriar o aplicativo web **GaitaLab** do zero em qualquer IA (Gemini, ChatGPT, Claude, etc.) mantendo 100% das funcionalidades, design, estrutura de dados e interatividade.

---

## 1. Visão Geral e Arquitetura
* **Tipo de Aplicação:** Single-Page Application (SPA) interativa em **arquivo único (`index.html`)**, pronta para deploy direto no **GitHub Pages** sem build step.
* **Idioma:** Português do Brasil (`pt-BR`).
* **Stack Tecnológica:**
  * HTML5 + JavaScript Vanilla (ES6+).
  * **Tailwind CSS** via CDN (`https://cdn.tailwindcss.com`) com tema escuro (`darkMode: 'class'`).
  * Fonte **Inter** via Google Fonts.
  * **Web Audio API** nativa (sem bibliotecas externas de áudio) para síntese sonora de notas de referência, tablaturas, efeito *Wah-Wah* e *glide* contínuo de *bend*.
  * **SVG inline interativo** para as 4 ilustrações didáticas.
  * **`localStorage`** para persistência automática de estado.
* **SEO & Publicação (GitHub Pages):**
  * Meta tags `description`, `theme-color` (`#0b1120`), Open Graph (`og:title`, `og:description`, `og:type`).
  * Favicon em SVG inline (`data:image/svg+xml`).

---

## 2. Funcionalidades do Aplicativo (Requisitos Funcionais)

### 2.1 Navegação, Barra de Progresso e Feedback
* **Troca de Abas em Tempo Real:** Alterna entre 6 seções sem recarregar a página, destacando a aba ativa e mantendo scroll horizontal suave no mobile.
* **Progresso Geral Dinâmico:** Calcula automaticamente a porcentagem de conclusão combinando as lições das 4 semanas (`WEEKS_DATA`) e os itens do checklist de 30 dias de bend (`BEND_WEEKS`), atualizando o header a cada alteração.
* **Notificações (Toasts):** Exibe avisos temporários no canto inferior direito (`success`, `warning`, `error`, `info`) para ações como tocar referência, registrar sessão, exportar/importar backup ou resetar.

### 2.2 Persistência, Backup e Restauração
* **Salvamento Automático (`localStorage`):** Toda marcação de lição, bloco diário, música dominada ou sessão registrada é salva imediatamente sob a chave `gaitalab_state_v1`.
* **Exportar JSON:** Gera e baixa um arquivo `gaitalab-progresso-YYYY-MM-DD.json` com o estado completo do usuário.
* **Importar JSON:** Lê um arquivo JSON selecionado pelo usuário, valida/normaliza os campos (`checked`, `dailyChecked`, `masteredSongs`, `sessions`), re-renderiza todas as abas e atualiza o progresso.
* **Resetar com Confirmação Segura:** Abre um modal próprio (sem `alert()`/`confirm()` nativo) alertando sobre a perda de dados antes de limpar o estado.

### 2.3 Roteiro de 4 Semanas (Aba 1)
* **Checklists por Semana:** 4 cards com progresso percentual individual e marcação persistente de lições e exercícios.
* **Legenda de Tablatura:** Explica visualmente sopro (`4`), aspiração (`-4`) e bend (`-4'`) com cores semânticas.

### 2.4 Treino Diário de 15 Minutos (Aba 2)
* **Cronômetros Regressivos Independentes:** Cada bloco (`180s`, `240s`, `180s`, `300s`) possui controles de **Iniciar/Pausar** e **Reiniciar**.
* **Conclusão Automática com Alerta Sonoro:** Ao chegar a `00:00`, o cronômetro para, marca o bloco como concluído no `localStorage`, dispara um bipe via Web Audio API e exibe toast.
* **Contador de Sessões:** Exibe **Sessões Hoje** (filtrado pela data `YYYY-MM-DD`) e **Total Geral**, com botão **`+ Registrar Sessão`**.

### 2.5 Repertório, Filtros e Áudio de Referência (Aba 3)
* **Filtro por Dificuldade:** Filtra as 13 músicas entre `Todas`, `Iniciante`, `Intermediário` e `Difícil / Avançado`.
* **Reprodução de Tablatura via Web Audio API:** O botão **Ouvir Referência** cancela reproduções anteriores e toca a sequência de notas da música usando `TAB_FREQ_MAP` e o `tempoMs` configurado.
* **Controle de Domínio:** Checkbox **Música dominada** por card com destaque visual em esmeralda e contador `X / 13`.
* **Dica Técnica e Tabela Comparativa:** Cada música traz orientação de embocadura/ritmo, complementada pela tabela *Puckering* vs. *Tongue Blocking*.

### 2.6 Plano de 30 Dias & Referência de Bend (Aba 4)
* **Afinador / Referência Sonoro-Visual:** Agrupa notas naturais e bends dos furos `-4`, `-2` e `-3` com seletor de duração (`1.2s`, `2.0s`, `3.0s`) e síntese em onda triangular.
* **Mapa de Afinação e Checklist Semanal:** Tabela de referência de semitons e 4 cards de acompanhamento (Dias 1–7, 8–14, 15–22 e 23–30).

### 2.7 Biblioteca & Lojas (Aba 5)
* **Acesso Externo Curado:** Cards organizados em Livros Essenciais, Vídeos/Canais e Lojas/Gaitas em C com links seguros (`target="_blank" rel="noopener noreferrer"`).

### 2.8 Ilustrações & Guia Visual Interativo (Aba 6)
* **Simulador de Empunhadura & Wah-Wah:** Alterna a abertura da mão direita no SVG e reproduz um *sawtooth* filtrado por `BiquadFilterNode` (`lowpass`) simulando a abertura/fechamento da câmara acústica.
* **Comparador Visual de Embocadura:** Alterna entre camadas SVG de *Puckering* (1 furo) e *Tongue Blocking* (4 furos com língua bloqueando 1–3).
* **Simulador Contínuo de Bend (`I` → `U`):** Slider de `0` a `100` que deforma o `<path>` da língua e do fluxo de ar, atualiza vogal/frequência (`293.7 Hz` → `277.2 Hz`) e modula em tempo real um oscilador contínuo quando ativo.
* **Mapa Interativo de 10 Furos:** Grade clicável de sopro e aspiração da gaita em C com destaque para bends (`-2`, `-3`, `-4`) e indicador da última nota tocada.

---

## 3. Design System & Layout
* **Tema:** Dark mode elegante (`bg-slate-950`, cards em `bg-slate-900` com bordas `border-slate-800`).
* **Paleta Semântica:**
  * **Âmbar (`amber-400`/`500`):** Destaque principal, notas aspiradas, progresso.
  * **Azul Celeste (`sky-300`/`400`):** Notas sopradas, embocadura *Puckering*.
  * **Rosa/Vermelho (`rose-300`/`400`):** *Bends* (`'`), alerta de reset.
  * **Esmeralda (`emerald-300`/`400`):** Músicas dominadas, sessões concluídas, sucesso.
* **Header Fixo (Sticky):**
  * Logo (`♪`) + título **GaitaLab** + badge `Diatônica C`.
  * Barra de **Progresso Geral (%)** (soma das lições das 4 semanas + checklist de 30 dias de bend).
  * Botões de ação rápida: **Exportar JSON**, **Importar JSON**, **Resetar** (com modal próprio de confirmação, sem `alert()`/`confirm()` nativo).
  * Navegação horizontal em **6 abas** com scroll lateral suave no mobile.
* **Feedback ao Usuário:** Sistema de **Toasts** animados no canto inferior direito (`success`, `warning`, `error`, `info`).

---

## 4. Modelo de Estado (`localStorage`)
* **Chave:** `gaitalab_state_v1`
* **Estrutura JSON:**
```json
{
  "checked": { "w1-l1": true, "bw1-1": false },
  "dailyChecked": { "d1": true },
  "masteredSongs": { "s-parabens": true },
  "sessions": ["2026-12-21"]
}
```
* **Backup:** Botão para download (`gaitalab-progresso-YYYY-MM-DD.json`) e input file para restauração com validação de JSON.

---

## 5. Estrutura das 6 Abas (Detalhamento de Dados)

### Aba 1: Roteiro 4 Semanas
* Card de visão geral com contadores (`Concluídas / Total` e `Sessões diárias`).
* Card **Guia Rápido de Tablaturas**:
  * Número puro (`4`) = Soprar (Azul)
  * Número negativo (`-4`) = Aspirar (Âmbar)
  * Apóstrofo (`-4'`) = Bend (Rose)
* 4 cards de semana com barra de progresso individual e checkboxes salvos no `localStorage`:
  1. **Semana 1:** Empunhadura, Respiração e Acordes (Empunhadura, O Trem `-123/123`, Articulação `TA-KA`).
  2. **Semana 2:** Nota Limpa (Single Notes) (Embocadura *Puckering*, Escala de Dó Maior, *Ode à Alegria*).
  3. **Semana 3:** Ritmo, Expressividade e Efeitos (*Wah-Wah* e Vibrato, Notas Longas, Riff de Blues).
  4. **Semana 4:** Introdução ao Bend (Mecânica *I → U*, Furo `-4`, Alternância `-4 → -4' → -4`).

### Aba 2: Treino Diário (15 min)
* Cabeçalho com contadores **Sessões Hoje**, **Total Geral** e botão **`+ Registrar Sessão`**.
* 4 blocos com checkbox e **cronômetro regressivo independente** (Iniciar / Pausar / Reiniciar + bipe via Web Audio API ao zerar):
  1. Respiração diafragmática e trem (`180s`).
  2. Notas limpas / Puckering na escala de C (`240s`).
  3. Teste de Tongue Blocking / oitavas ou slaps (`180s`).
  4. 1 música da lista em andamento lento (`300s`).

### Aba 3: Músicas & Tabs (13 Músicas)
* **Filtros por dificuldade:** `Todas (13)`, `Iniciante (5)`, `Intermediário (4)`, `Difícil / Avançado (4)`.
* Contador de **Repertório dominado (`X / 13`)**.
* Cada card exibe:
  * Título + badge colorido de nível.
  * Botão **`Ouvir Referência`** (toca a tablatura nota por nota via Web Audio API usando o mapa de frequências da gaita em C).
  * Checkbox **`Música dominada`** (salvo no `localStorage`).
  * Tablatura em *pills* coloridas (Azul = Soprar, Âmbar = Aspirar, Rose = Bend).
  * Caixa de **Dica Técnica**.
* **Repertório incluído:**
  * *Iniciante:* Parabéns pra Você, Brilha Brilha Estrelinha, Asa Branca, Oh! Susanna, Love Me Do.
  * *Intermediário:* Hoochie Coochie Man, Heart of Gold, Manish Boy, When the Saints Go Marching In (Blues).
  * *Difícil / Avançado:* Juke (Little Walter), Whammer Jammer, Summertime, Blues em 12 Compassos Completo.
* **Tabela Comparativa:** *Puckering* vs. *Tongue Blocking*.

### Aba 4: Plano 30 Dias (Bend Limpo)
* **Afinador / Referência de Áudio (Web Audio API)** com seletor de duração (`1.2s`, `2.0s`, `3.0s`):
  * Furo `-4`: `-4` (D4 `293.66 Hz`), `-4'` (Db4 `277.18 Hz`).
  * Furo `-2`: `-2` (G3 `196.00 Hz`), `-2'` (F#3 `185.00 Hz`), `-2''` (F3 `174.61 Hz`).
  * Furo `-3`: `-3` (B3 `246.94 Hz`), `-3'` (Bb3 `233.08 Hz`), `-3''` (A3 `220.00 Hz`), `-3'''` (Ab3 `207.65 Hz`).
* Tabela **Mapa de Afinação dos Bends (Gaita em C)**.
* Checklist de 4 semanas (Dias 1–7 `-4`, Dias 8–14 `-2`, Dias 15–22 `-3`, Dias 23–30 Integração).

### Aba 5: Biblioteca & Lojas
Cards com links externos (`target="_blank" rel="noopener noreferrer"`) divididos em 3 categorias:
* **Livros Essenciais:** *Blues Harmonica for Dummies* (Winslow Yerxa), *Harmonica For Dummies* (Winslow Yerxa), *O Método de Gaita Diatônica* (Flávio Guimarães).
* **Vídeos & Canais no YouTube:** Adam Gussow, Tomlin Harmonica School, Gaita na Prática (PT-BR).
* **Lojas & Gaitas Recomendadas (C):** Hohner Special 20 (C), Hohner Marine Band 1896 (C), Harmonica.com.

### Aba 6: Ilustrações & Guia Visual (4 Diagramas SVG Interativos)
1. **Empunhadura & Efeito Wah-Wah:** SVG da mão esquerda (fixa) e mão direita (móvel) com botão para animar abertura/fechamento da câmara acústica + botão **`Ouvir Efeito`** (filtro passa-baixa modulado em `G3` via Web Audio API).
2. **Puckering vs. Tongue Blocking:** SVG com 6 furos alternável via 2 botões (`Puckering (1 furo)` / `Tongue Blocking (4 furos)`), mostrando visualmente o foco labial vs. a língua tampando os furos 1–3.
3. **Mecânica do Bend (Posição da Língua):** SVG em corte lateral com slider **`I` → `U`** que move dinamicamente o `<path>` da língua e do fluxo de ar, exibe a vogal/frequência (`D4` → `Db4`) e permite tocar nota contínua que altera a frequência em tempo real.
4. **Mapa Interativo — 10 Furos (Gaita em C):** Grade horizontal de 10 furos clicáveis (Sopro em cima, Número no meio, Aspiração embaixo com destaque em rose para os furos `-2`, `-3` e `-4`). Exibe a última nota tocada e reproduz a frequência exata ao clicar.

---

## 6. Prompt Pronto para Colar em Outra IA
> "Atue como um desenvolvedor front-end sênior. Crie o aplicativo web completo **GaitaLab — Roteiro de Gaita Diatônica (C)** em um **único arquivo `index.html`**, seguindo rigorosamente toda a especificação acima (incluindo a seção 2 de Funcionalidades): Tailwind CSS via CDN (dark mode), fonte Inter, Web Audio API para áudio de referência, 6 abas (Roteiro 4 Semanas, Treino Diário 15 min com cronômetros, 13 Músicas & Tabs com filtros e áudio, Plano 30 Dias de Bend com afinador, Biblioteca & Lojas, e 4 Ilustrações SVG interativas) e persistência completa em `localStorage` com Exportar/Importar JSON e modal de reset."