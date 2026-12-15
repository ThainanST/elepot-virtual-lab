<p align="center">
  <img src="assets/banner.svg" alt="Laboratório virtual de Eletrônica de Potência — os semicondutores da Prática 0 numa bancada virtual" width="100%">
</p>

<p align="center">
  <a href="https://thainanst.github.io/elepot-virtual-lab/"><b>🚀 Abrir o laboratório virtual</b></a>
  &nbsp;·&nbsp;
  <a href="#-material-de-apoio">📚 Slides e roteiros</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ThainanST/elepot-virtual-lab/issues">🐞 Reportar um erro</a>
</p>

---

## 🔬 O que é isso?

Ensaios virtuais dos semicondutores de potência da **Prática 0** da disciplina **ELT581 – Eletrônica de Potência**, do Departamento de Engenharia Elétrica (DEELT/ICEA) da UFOP, campus João Monlevade.

Cada experimento reproduz o **roteiro de laboratório numa bancada virtual**: você mexe nos controles, registra as leituras, e **as tabelas e figuras do roteiro se preenchem sozinhas**. Além disso, cada experimento tem:

- **animação 3D** do que acontece dentro do dispositivo;
- **simulação de chaveamento**, onde dá para forçar o dispositivo até queimar 🔥 (só no simulador!);
- **documentação** com teoria e exemplos numéricos resolvidos;
- um **modelo avançado** com os parâmetros editáveis.

Roda direto no navegador, sem instalar nada, no computador ou no celular. 📱💻

<p align="center">
  <img src="assets/inicio.png" alt="Página inicial do laboratório virtual, com o caminho sugerido e os cinco experimentos da Prática 0" width="100%">
</p>

---

## 🧪 Experimentos

A ordem é a mesma das aulas e do roteiro.

| Exp. | Dispositivo | Situação | Abrir |
| :---: | --- | --- | --- |
| 0 | Diodo de potência | ✅ Pronto | [diodo](https://thainanst.github.io/elepot-virtual-lab/src/diodo.html) |
| 1 | Tiristor (SCR) | 🚧 Em construção | [tiristor](https://thainanst.github.io/elepot-virtual-lab/src/tiristor.html) |
| 2 | BJT de potência | 🚧 Em construção | [bjt](https://thainanst.github.io/elepot-virtual-lab/src/bjt.html) |
| 3 | MOSFET de potência | 🚧 Em construção | [mosfet](https://thainanst.github.io/elepot-virtual-lab/src/mosfet.html) |
| 4 | IGBT | ✅ Pronto | [igbt](https://thainanst.github.io/elepot-virtual-lab/src/igbt.html) |

### 🧭 Um caminho sugerido

1. 📖 **Estude o assunto** nos slides da disciplina.
2. 📝 **Leia o roteiro** do experimento.
3. 🔧 **Faça o ensaio virtual**: monte a bancada, varie a fonte e registre as leituras.
4. 🔥 **Explore os limites** na seção *Chaveamento*: aumente a frequência, a corrente e a tensão até o dispositivo falhar, e veja por quê.

---

## 🔧 Bancada e tabelas

O circuito do roteiro, em **esquema** ou em **protoboard 3D**, com fonte, potenciômetro e medidores.

- Escolha o dispositivo, a polarização e a tensão da fonte.
- O botão **Registrar leitura** preenche as tabelas do roteiro e desenha as figuras, ponto a ponto.
- As tabelas podem ser **copiadas em CSV** para o relatório.

<p align="center">
  <img src="assets/diodo_bancada.png" alt="Bancada do diodo: dispositivo MUR860, circuito com fonte variável e resistor de carga, medidores digitais e a etapa do roteiro" width="49%">
  <img src="assets/diodo_tabelas.png" alt="Tabela 1 do roteiro preenchida com as leituras e a Figura 1 com a curva característica do diodo" width="49%">
</p>

---

## 🧊 Animação 3D

O que acontece **dentro do dispositivo** conforme você muda a tensão: portadores, junções, região de depleção e canal. Arraste para girar, use a roda para aproximar.

<p align="center">
  <img src="assets/diodo_animacao.png" alt="Animação 3D do diodo, com as regiões p e n, a depleção e os portadores, e o painel de polarização" width="49%">
  <img src="assets/igbt_animacao.png" alt="Animação 3D do IGBT, com porta, emissor, coletor e as regiões internas" width="49%">
</p>

---

## ⚡ Chaveamento: leve o dispositivo ao limite

- Formas de onda de **ligação e desligamento**.
- **Perdas** de condução e de chaveamento, e a **temperatura da junção**.
- **Modos de falha**, com experimentos prontos para levar o dispositivo ao limite: avalanche, térmica, fuga térmica, sobrecorrente…

> ⚠️ Os experimentos que "queimam" o dispositivo existem **só no simulador**. Não tente reproduzi-los na bancada real.

<p align="center">
  <img src="assets/igbt_chaveamento.png" alt="Chaveamento do IGBT num chopper step-down com carga indutiva: parâmetros, temperatura da junção, perdas e modos de falha" width="100%">
</p>

---

## 📖 Documentação e modelo

- **Documentação**: teoria baseada nos slides da disciplina, encapsulamentos em 3D, *gate drivers* e **exemplos numéricos resolvidos**.
- **Modelo (avançado)**: família de curvas, efeito da temperatura e **parâmetros do modelo editáveis**. Dá para comparar dispositivos lado a lado.

<p align="center">
  <img src="assets/diodo_documentacao.png" alt="Documentação do diodo, com o índice de assuntos e a seção sobre semicondutores" width="49%">
  <img src="assets/diodo_modelo.png" alt="Modelo do diodo: curvas V × I de vários diodos comparadas, com a temperatura ajustável" width="49%">
</p>

Os gráficos têm o botão **⤢ eixos** para ajustar a escala: **arraste um retângulo** para ampliar e dê um **duplo clique** para voltar ao automático. 🔍

---

## 🔩 Dispositivos disponíveis

| Tipo | Modelos |
| --- | --- |
| **Diodos** | 1N4007, 1N5408, MUR860 (ultrarrápido), MBR20100CT (Schottky), C3D10060A (SiC Schottky) |
| **IGBTs** | IRG4BC20UD (o do roteiro), IRG4BC30UD, IXGP12N60CD1, STGP10H60DF, STGP15H60DF, STGP20H60DF, IKP10N60T, IKP15N60T |

Os parâmetros dos modelos foram ajustados aos datasheets. São **modelos didáticos**: reproduzem o comportamento típico, não substituem o datasheet.

---

## 📱 No celular

<p align="center">
  <img src="assets/celular.png" alt="Bancada do diodo no celular" width="32%">
</p>

---

## 📚 Material de apoio

### 📊 Slides

| Módulo | Assunto |
| --- | --- |
| 1.2 | [Cálculo de potência e semicondutores – Diodo](<slides/Módulo 1.2 - Cálculo de potência e semicondutores - (Diodo).pptx>) |
| 1.3 | [Cálculo de potência e semicondutores – Tiristor](<slides/Módulo 1.3 - Cálculo de potência e semicondutores - (Tiristor).pptx>) |
| 1.4 | [Cálculo de potência e semicondutores – TBJ](<slides/Módulo 1.4 - Cálculo de potência e semicondutores - (TBJ).pptx>) |
| 1.5 | [Cálculo de potência e semicondutores – MOSFET](<slides/Módulo 1.5 - Cálculo de potência e semicondutores - (MOSFET).pptx>) |
| 1.6 | [Cálculo de potência e semicondutores – IGBT](<slides/Módulo 1.6 - Cálculo de potência e semicondutores - (IGBT).pptx>) |

### 📝 Roteiros da Prática 0

| Exp. | Roteiro |
| :---: | --- |
| 0 | [Diodo](<roteiros/Prática 0 (Exp 0) - Diodo.docx>) |
| 1 | [Tiristor](<roteiros/Prática 0 (Exp 1) - Tiristor.docx>) |
| 2 | [BJT de potência](<roteiros/Prática 0 (Exp 2) - BJT de Potência.docx>) |
| 3 | [MOSFETs](<roteiros/Prática 0 (Exp 3) - MOSFETS.docx>) |
| 4 | [IGBT](<roteiros/Prática 0 (Exp 4) - IGBT.docx>) |

> No GitHub, arquivos `.pptx` e `.docx` não abrem no navegador. Ao clicar no link, use o botão de download.

---

## 🙋 Achou algo estranho?

Bug na tela, conta que não fecha, curva estranha ou texto errado? Ajude a melhorar!
👉 [Abra uma issue aqui](https://github.com/ThainanST/elepot-virtual-lab/issues) (é preciso ter uma conta no GitHub).

Pela [página de contato](https://thainanst.github.io/elepot-virtual-lab/src/contato.html), o relato **já abre com os campos para preencher**. No site, o link **Achou um erro? Fale conosco** fica no rodapé de todas as páginas. Sugestões de melhoria também são bem-vindas pelo mesmo caminho.

Para resolver mais rápido, conte:

- **o que aconteceu** e **o que você esperava** (se for um valor, qual deveria dar e de onde veio: datasheet, slide, medição na bancada);
- **como repetir**: o experimento, a seção, o dispositivo e os valores usados;
- **navegador e aparelho** (ex.: Chrome no Android);
- se puder, um **print** da tela.

---

## ⚠️ Aviso

Este é um **material didático**. Os modelos são simplificados e têm parâmetros ajustados a valores típicos de datasheets.

- Os resultados **não substituem** o datasheet do fabricante, simulações com modelos validados nem o projeto de engenharia.
- Os experimentos que "queimam" o dispositivo existem **só no simulador**: não tente reproduzi-los na bancada real.
- O conteúdo é oferecido como está, sem garantia, e pode conter erros.
- Os nomes de componentes e fabricantes pertencem aos seus donos e aparecem apenas como referência técnica.
- O site **não coleta dados pessoais**: as leituras registradas ficam só no navegador de quem usa.

O aviso completo está na [página de contato](https://thainanst.github.io/elepot-virtual-lab/src/contato.html#aviso).

<details>
<summary>🛠️ Para quem vai manter o projeto</summary>

<br>

**Organização do repositório:**

```
elepot-virtual-lab/
├── index.html        → redireciona para src/ (página inicial do GitHub Pages)
├── .nojekyll         → o GitHub Pages serve os arquivos como estão
├── assets/           → banner e imagens deste README
├── src/              → a aplicação
│   ├── index.html    → página inicial com os experimentos
│   ├── diodo.html    → Exp. 0
│   ├── tiristor.html → Exp. 1 (em construção)
│   ├── bjt.html      → Exp. 2 (em construção)
│   ├── mosfet.html   → Exp. 3 (em construção)
│   ├── igbt.html     → Exp. 4
│   ├── contato.html  → como relatar erros + aviso legal
│   └── assets/       → estilos compartilhados (lab.css, shell.css)
├── slides/           → slides da disciplina (.pptx)
└── roteiros/         → roteiros da Prática 0 (.docx)
```

A aplicação é estática: HTML, CSS e JavaScript puro, **sem etapa de compilação**. Cada experimento é um arquivo HTML autocontido. As bibliotecas externas vêm de CDN: [three.js](https://threejs.org/) r128 (3D) e [KaTeX](https://katex.org/) (equações).

**Rodar localmente:** abra `src/index.html` no navegador. Para que tudo funcione igual ao site, sirva a pasta com um servidor local (é preciso internet para carregar o three.js e o KaTeX):

```bash
python -m http.server 8000
# depois abra http://localhost:8000
```

**Publicar no GitHub Pages:**

1. No repositório, abra **Settings → Pages**.
2. Em *Build and deployment*, escolha **Deploy from a branch**.
3. Selecione o branch **main** e a pasta **/ (root)**, e salve.
4. Em um ou dois minutos o site fica disponível em `https://thainanst.github.io/elepot-virtual-lab/`.

</details>

---

<p align="center">
  Feito com ⚡ para a disciplina <b>ELT581 · Eletrônica de Potência</b><br>
  por <b>Prof. Thainan</b> · <b>Departamento de Engenharia Elétrica · DEELT/ICEA · UFOP</b><br>
  <sub>João Monlevade · Minas Gerais</sub>
</p>
