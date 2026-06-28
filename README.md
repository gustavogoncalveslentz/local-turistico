# 🗺️ Local Turístico - Conheça Busan

Visualização do projeto: [Link para o Deploy](https://gustavogoncalveslentz.github.io/local-turistico/)

![Preview do Projeto](./assets/images/image%20(3).svg)

## 💻 Sobre o Projeto

O **Local Turístico** é uma página web dedicada a apresentar as atrações, cultura e culinária de Busan, a segunda maior cidade da Coreia do Sul. O projeto foi desenvolvido com foco em **semântica HTML estruturada**, **CSS Moderno (incluindo nesting nativo)** e **design clean**, simulando um cenário real de entrega de interface a partir de especificações de design (Pixel Perfect).

O principal objetivo técnico deste projeto foi consolidar conceitos fundamentais de estilização avançada, gerenciamento de layout e arquitetura CSS escalável.

---

## 🛠️ Tecnologias e Ferramentas

* **HTML:** Estruturação semântica completa (`<main>`, `<section>`, `<ul>`, etc.) garantindo acessibilidade e SEO básico.
* **CSS Moderno:** 
  * Uso de **CSS Nesting** nativo para organização do código.
  * **Custom Properties (Variáveis CSS)** para uma gestão centralizada de paleta de cores e tipografia (`--text-primary`, `--h1`, etc.).
* **Google Fonts:** Integração da família tipográfica *Open Sans* com múltiplos pesos para refinamento visual.

---

## 🚀 Desafios Superados & Aprendizados Técnicos

Durante o desenvolvimento desta interface, foram aplicados conceitos avançados de CSS para resolver problemas comuns de renderização e comportamento de elementos em tela:

* **Controle Avançado de Mídia (`<img>`):** Ajuste de comportamento de tags inline de imagem para blocos puros (`display: block` e `width: 100%`), utilizando `object-fit: cover` para evitar distorções de proporção em telas diferentes.
* **Seletores Avançados e Pseudo-classes:** Implementação de estilização granular sem poluir o HTML com classes desnecessárias, utilizando seletores estruturais como `:nth-child()` e controle refinado de marcadores de lista com `::marker`.
* **Escopo e Herança de Estilos:** Resolução de conflitos de especificidade em propriedades de texto e links herdados.

---

## 📂 Estrutura de Arquivos

```text
├── assets/
│   └── images/          # Assets visuais e imagens da página
├── styles/
│   └── index.css        # Arquivo de estilização centralizado (Variáveis + Nesting)
├── index.html           # Arquivo principal de marcação HTML5
└── README.md            # Documentação do projeto
