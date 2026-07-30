# Visita Virtual — Clínica Azul Marinho

Visita virtual interativa (mobile-first) da **Clínica Azul Marinho** — clínica de
terapia infantil / TEA com base em ABA, em Vila da Penha, Rio de Janeiro.

O material **complementa a landing page** que está no ar em campanha
(https://lp.azulmarinhoclinica.com/). O fluxo é: o lead chega pelo WhatsApp, abre
este link no celular e "conhece a clínica por dentro" antes de fechar o atendimento.
Serve para converter leads de longe, que hesitam por não conhecer o espaço físico.

## Como é distribuído

É **uma página só** (`index.html`), hospedada no **GitHub Pages**. O link do Pages é
colado nas mensagens/campanha de WhatsApp. O visitante abre no navegador do celular,
navega pelos ambientes e volta para o atendimento por um botão de WhatsApp sempre visível.

## Arquitetura (não alterar sem necessidade)

Navegação **hub-and-spoke**: uma tela de **menu** com 3 cards, e cada card leva a uma
"trilha". Dá para voltar ao menu a qualquer momento (botão "‹ Menu").

1. **Nosso espaço** — tour de 14 fotos, estilo *stories* (avança por toque/tap, swipe
   ou teclas ←/→; segurar pausa). No fim aparece uma tela de próximos passos.
2. **Especialidades** — as terapias oferecidas.
3. **Nossa equipe** — formação + galeria de certificados (abre um overlay).

Cada card ganha um ✓ quando visitado. Toda a interação é feita em **JavaScript** (um
único bloco `<script>` no fim do arquivo).

---

## Como editar as 14 legendas dos ambientes

As legendas do tour são os únicos textos que precisam de revisão. Cada ambiente está
marcado no HTML com um comentário fácil de achar. Procure por **`AMBIENTE`** no arquivo
(ex.: `AMBIENTE 03`) e você cai direto na legenda certa. Cada bloco tem esta forma:

```html
<!-- ==== AMBIENTE 01 — editar TÍTULO (<h2>) e LEGENDA (<p>) · título atual: "Recepção" ==== -->
<figcaption><span class="amb-line"></span><h2>Recepção</h2><p>O primeiro acolhimento: ...</p></figcaption>
```

- Troque o texto **dentro de `<h2>...</h2>`** (título curto do ambiente).
- Troque o texto **dentro de `<p>...</p>`** (a frase de apoio).
- **Não** mexa em `<span class="amb-line"></span>`, nem na `<div class="ph" ...>` logo
  acima (é a foto, em base64 — ver seção sobre base64).

### Mapa: nº do slide → título atual

| # | Título atual (a revisar) |
|---|--------------------------|
| 01 | Recepção |
| 02 | Espaço terapêutico |
| 03 | Ambiente de estímulo |
| 04 | Área de convivência |
| 05 | Sala de atendimento |
| 06 | Estimulação sensóriomotora |
| 07 | Espaço lúdico |
| 08 | Ambiente terapêutico |
| 09 | Sala de desenvolvimento |
| 10 | Espaço de acolhimento |
| 11 | Sala de atividades |
| 12 | Nosso espaço |
| 13 | Ambiente preparado |
| 14 | Cuidado em cada detalhe |

> Os títulos de hoje são **genéricos/provisórios** e devem ser substituídos pelos nomes
> reais de cada ambiente.

---

## Como trocar o número / mensagem do WhatsApp

Há **um único lugar** para editar. No topo do bloco `<script>` (perto do fim do arquivo)
existe um bloco `CONFIG — WhatsApp`:

```js
const WHATSAPP_PHONE = '552134204902';
const WHATSAPP_MSG   = 'Acabei de ver a visita virtual da Azul Marinho e quero continuar o atendimento';
```

- `WHATSAPP_PHONE`: DDI + DDD + número, **só dígitos** (ex.: 55 21 3420-4902 → `552134204902`).
- `WHATSAPP_MSG`: texto que já vem digitado para o lead ao abrir o WhatsApp.

Ao carregar a página, o script aplica esse link a **todos** os botões de WhatsApp (o
"Voltar ao atendimento" do menu e os ícones nas barras dos tours). Os `href` fixos que
aparecem no HTML são apenas *fallback* — **não precisa editá-los**; basta mudar a CONFIG.

---

## Cores e fontes da marca

Definidas em um único lugar, no `<style>` do topo (`:root`):

| Nome | Hex | Uso |
|------|-----|-----|
| Royal Blue Dark | `#181f54` | fundo / base |
| Coral (Middle Red) | `#f2856a` | destaques / CTAs |
| Alabaster | `#ede6d9` | tom claro da marca |
| Opal | `#c0d5d5` | tom auxiliar |

Fontes (via Google Fonts): **Numans** (títulos) e **Yaldevi** (corpo).

> ⚠️ **Não altere** paleta nem fontes sem necessidade — são a identidade visual da clínica.

---

## Certificados: ligar / desligar os links

Na trilha **Nossa equipe**, a galeria de certificados tem 12 itens `<a class="cert-row">`,
cada um apontando para um PDF no Google Drive. **Eles só abrem para o público se a pasta
do Drive estiver como "qualquer pessoa com o link".**

**Para desligar (deixar os certificados como texto, sem link):** troque cada
`<a class="cert-row" href="..." target="_blank" rel="noopener">` por
`<div class="cert-row">` e o `</a>` correspondente por `</div>`. O texto e o visual
continuam iguais; só deixa de ser clicável. (Peça que eu faço essa troca quando decidir.)

Para religar, é só voltar para `<a class="cert-row" href="LINK_DO_DRIVE" ...>`.

---

## Por que as imagens estão em base64 (arquivo autossuficiente)

As 14 fotos, a logo e o símbolo estão **embutidos no próprio HTML** como *data URIs*
(`data:image/...;base64,...`). Isso deixa o arquivo **único e portátil**: não depende de
Google Drive nem de nenhuma imagem externa — carrega mesmo se qualquer serviço de fora
sair do ar. As únicas coisas que vêm da web são a fonte (Google Fonts) e os links de
saída (WhatsApp + PDFs dos certificados).

> ⚠️ **Nunca** remova, reescreva ou "otimize" as strings `data:image/...;base64,...`,
> e **não** quebre o arquivo em vários assets. Ele deve continuar sendo um HTML único.
> Por isso ele é "grande" (~2,4 MB) — é esperado e proposital.

---

## Rodar localmente

Basta abrir o `index.html` no navegador (duplo clique). Como é um arquivo único, não
precisa de servidor. Se preferir servir por HTTP (útil em alguns celulares):

```bash
python3 -m http.server 8000
# depois abra http://localhost:8000
```

## Como o GitHub Pages publica

O repositório está configurado para servir o **GitHub Pages a partir da branch `main`,
pasta raiz (`/`)**. Como o arquivo se chama `index.html`, a URL do Pages já abre a visita
virtual direto. A cada `git push` na `main`, o Pages republica automaticamente em alguns
minutos.

---

### Estrutura do projeto

```
index.html    → a visita virtual (arquivo único, autossuficiente)
README.md     → este guia
.gitignore    → ignora arquivos de sistema (.DS_Store etc.)
```
