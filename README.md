# Laboratório virtual de Eletrônica de Potência

Ensaios virtuais dos semicondutores de potência da **Prática 0** da disciplina **ELT581 – Eletrônica de Potência**, do Departamento de Engenharia Elétrica (DEELT/ICEA) da UFOP, campus João Monlevade.

Cada experimento reproduz o roteiro de laboratório numa bancada virtual: você mexe nos controles, registra as leituras, e as tabelas e figuras do roteiro se preenchem sozinhas. Há também animação 3D, simulação de chaveamento (dá para forçar o dispositivo até queimar), documentação com teoria e exemplos numéricos, e um modelo avançado com os parâmetros editáveis.

## 🔗 Acesse a aplicação

**👉 [thainanst.github.io/elepot-virtual-lab](https://thainanst.github.io/elepot-virtual-lab/)**

Ela roda direto no navegador, sem instalar nada, no computador ou no celular.

## Experimentos

A ordem é a mesma das aulas e do roteiro.

| Exp. | Dispositivo | Situação | Abrir |
|:---:|---|---|---|
| 0 | Diodo de potência | ✅ Pronto | [diodo](https://thainanst.github.io/elepot-virtual-lab/src/diodo.html) |
| 1 | Tiristor (SCR) | 🚧 Em construção | [tiristor](https://thainanst.github.io/elepot-virtual-lab/src/tiristor.html) |
| 2 | BJT de potência | 🚧 Em construção | [bjt](https://thainanst.github.io/elepot-virtual-lab/src/bjt.html) |
| 3 | MOSFET de potência | 🚧 Em construção | [mosfet](https://thainanst.github.io/elepot-virtual-lab/src/mosfet.html) |
| 4 | IGBT | ✅ Pronto | [igbt](https://thainanst.github.io/elepot-virtual-lab/src/igbt.html) |

Cada experimento pronto tem as seções:

- **Bancada e tabelas**: o circuito do roteiro (esquema ou protoboard 3D), com fonte, potenciômetro e medidores. O botão *Registrar leitura* preenche as tabelas e desenha as figuras. As tabelas podem ser copiadas em CSV.
- **Animação 3D**: o que acontece dentro do dispositivo (portadores, junções, canal) conforme você muda a tensão.
- **Chaveamento**: formas de onda de ligação e desligamento, perdas, temperatura da junção e modos de falha. Há experimentos prontos para levar o dispositivo ao limite.
- **Documentação**: teoria baseada nos slides da disciplina, encapsulamentos em 3D, gate drivers e exemplos numéricos resolvidos.
- **Modelo (avançado)**: família de curvas, efeito da temperatura e parâmetros do modelo editáveis.

Os gráficos têm o botão **⤢ eixos** para ajustar a escala: arraste um retângulo para ampliar e dê um duplo clique para voltar ao automático.

### Dispositivos disponíveis

- **Diodos:** 1N4007, 1N5408, MUR860 (ultrarrápido), MBR20100CT (Schottky), C3D10060A (SiC Schottky).
- **IGBTs:** IRG4BC20UD (o do roteiro), IRG4BC30UD, IXGP12N60CD1, STGP10H60DF, STGP15H60DF, STGP20H60DF, IKP10N60T, IKP15N60T.

Os parâmetros dos modelos foram ajustados aos datasheets. São modelos didáticos: reproduzem o comportamento típico, não substituem o datasheet.

## Material de apoio

### Slides

| Módulo | Assunto |
|---|---|
| 1.2 | [Cálculo de potência e semicondutores – Diodo](<slides/Módulo 1.2 - Cálculo de potência e semicondutores - (Diodo).pptx>) |
| 1.3 | [Cálculo de potência e semicondutores – Tiristor](<slides/Módulo 1.3 - Cálculo de potência e semicondutores - (Tiristor).pptx>) |
| 1.4 | [Cálculo de potência e semicondutores – TBJ](<slides/Módulo 1.4 - Cálculo de potência e semicondutores - (TBJ).pptx>) |
| 1.5 | [Cálculo de potência e semicondutores – MOSFET](<slides/Módulo 1.5 - Cálculo de potência e semicondutores - (MOSFET).pptx>) |
| 1.6 | [Cálculo de potência e semicondutores – IGBT](<slides/Módulo 1.6 - Cálculo de potência e semicondutores - (IGBT).pptx>) |

### Roteiros da Prática 0

| Exp. | Roteiro |
|:---:|---|
| 0 | [Diodo](<roteiros/Prática 0 (Exp 0) - Diodo.docx>) |
| 1 | [Tiristor](<roteiros/Prática 0 (Exp 1) - Tiristor.docx>) |
| 2 | [BJT de potência](<roteiros/Prática 0 (Exp 2) - BJT de Potência.docx>) |
| 3 | [MOSFETs](<roteiros/Prática 0 (Exp 3) - MOSFETS.docx>) |
| 4 | [IGBT](<roteiros/Prática 0 (Exp 4) - IGBT.docx>) |

> No GitHub, arquivos .pptx e .docx não abrem no navegador. Ao clicar no link, use o botão de download.

## Organização do repositório

```
elepot-virtual-lab/
├── index.html        → redireciona para src/ (página inicial do GitHub Pages)
├── .nojekyll         → o GitHub Pages serve os arquivos como estão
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

A aplicação é estática: HTML, CSS e JavaScript puro, sem etapa de compilação. Cada experimento é um arquivo HTML autocontido. As bibliotecas externas vêm de CDN: [three.js](https://threejs.org/) r128 (3D) e [KaTeX](https://katex.org/) (equações).

## Rodar localmente

Abra `src/index.html` no navegador. Para que tudo funcione igual ao site, sirva a pasta com um servidor local:

```bash
python -m http.server 8000
# depois abra http://localhost:8000
```

É preciso internet para carregar o three.js e o KaTeX.

## Publicar no GitHub Pages

1. No repositório, abra **Settings → Pages**.
2. Em *Build and deployment*, escolha **Deploy from a branch**.
3. Selecione o branch **main** e a pasta **/ (root)**, e salve.
4. Em um ou dois minutos o site fica disponível em `https://thainanst.github.io/elepot-virtual-lab/`.

## Achou um erro?

Bug na tela, conta que não fecha, curva estranha ou texto errado: **[relate aqui](https://github.com/ThainanST/elepot-virtual-lab/issues)** (é preciso ter uma conta no GitHub). Pela [página de contato](https://thainanst.github.io/elepot-virtual-lab/src/contato.html), o relato já abre com os campos para preencher. Sugestões de melhoria também são bem-vindas pelo mesmo caminho. No site, o link **Achou um erro? Fale conosco** fica no rodapé de todas as páginas.

## Aviso

Este é um **material didático**. Os modelos são simplificados e têm parâmetros ajustados a valores típicos de datasheets. Os resultados **não substituem** o datasheet do fabricante, simulações com modelos validados nem o projeto de engenharia. Os experimentos que "queimam" o dispositivo existem só no simulador: não tente reproduzi-los na bancada real. O conteúdo é oferecido como está, sem garantia, e pode conter erros. Os nomes de componentes e fabricantes pertencem aos seus donos e aparecem apenas como referência técnica. O site não coleta dados pessoais: as leituras registradas ficam só no navegador de quem usa. O aviso completo está na [página de contato](https://thainanst.github.io/elepot-virtual-lab/src/contato.html#aviso).

## Autor

Prof. Thainan – DEELT/ICEA/UFOP, João Monlevade.
