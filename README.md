# 🎹 Piano Virtual

Um piano virtual interativo de **3 oitavas (36 teclas)** desenvolvido com HTML5, CSS3 e JavaScript puro (Vanilla JS). O projeto simula a experiência de um piano real no navegador, contando com polifonia, suporte completo ao teclado físico, guia visual de atalhos e layout responsivo adaptado para desktops, tablets e smartphones.

![Preview do Piano Virtual](./preview.png)
> *Dica: Salve a captura de tela do projeto como `preview.png` na raiz do repositório para exibi-la aqui.*

---

## ✨ Funcionalidades

- **3 Oitavas Completas (C3 a B5):** Inclui 21 teclas brancas e 15 teclas pretas (sustenidos/bemóis) com nomenclatura musical em português (*Dó, Ré, Mi...*).
- **Áudio Realista com Polifonia:** Cada toque instancia um novo objeto `Audio`, permitindo tocar acordes simultâneos e mantendo o caimento (*decay*) natural da nota mesmo após soltar a tecla.
- **Mapeamento Físico de Teclado (`event.code`):** Suporte completo ao teclado do computador utilizando códigos físicos de tecla, garantindo consistência independentemente do layout ABNT/Internacional e bloqueando repetição automática (`event.repeat`).
- **Legendas Interativas (Toggle):** Botão **"Atalhos do Teclado"** que exibe ou oculta badges coloridas indicando qual tecla física corresponde a cada nota musical.
- **Responsividade Inteligente:**
  - **Smartphones (Modo Retrato):** Exibe um aviso animado solicitando que o usuário gire o dispositivo para a horizontal.
  - **Smartphones (Modo Paisagem):** Oculta menus desnecessários e expande o teclado para ocupar a tela inteira, otimizando a área de toque.
  - **Tablets:** Adapta proporcionalmente as 36 teclas à largura da tela sem cortes laterais.

---

## ⌨️ Mapeamento de Atalhos

O teclado do computador foi dividido em três regiões para representar as três oitavas do piano:

| Oitava | Notas Brancas (Dó a Si) | Notas Pretas (Dó# a Lá#) |
| :--- | :--- | :--- |
| **1ª Oitava (Grave - C3 a B3)** | `Tab`, `Q`, `W`, `E`, `R`, `T`, `Y` | `´` (Backquote), `1`, `3`, `4`, `5` |
| **2ª Oitava (Média - C4 a B4)** | `U`, `I`, `O`, `P`, `[`, `]`, `\` | `7`, `8`, `0`, `-`, `=` |
| **3ª Oitava (Aguda - C5 a B5)** | `Del`, `End`, `PgDn`, `Num 7`, `Num 8`, `Num 9`, `Num +` | `Ins`, `Home`, `NumLock`, `Num /`, `Num *` |

---

## 🛠️ Tecnologias Utilizadas

- **HTML5:** Estrutura semântica das teclas utilizando atributos `data-nota` e `data-atalho`.
- **CSS3:** Estilização moderna com Flexbox, pseudo-elementos (`::before`) para os badges de atalho, animações `@keyframes` e `@media queries` específicas para orientação e dispositivos *touch* (`pointer: coarse`).
- **JavaScript (ES6+):** Manipulação do DOM, eventos de mouse (`mousedown`, `mouseup`, `mouseleave`), eventos de teclado (`keydown`, `keyup`) e reprodução de áudio via Web Audio API (`new Audio()`).

---

## 📂 Estrutura de Pastas

```text
piano-js/
├── audios/          # Arquivos de áudio (.mp3) nomeados por nota (ex: C3.mp3, Db3.mp3...)
├── index.html       # Estrutura principal da aplicação
├── style.css        # Estilos visuais, badges e regras de responsividade
├── main.js          # Lógica de áudio, mapeamento de teclas e controles
└── README.md        # Documentação do projeto
