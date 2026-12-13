# ⚔️ Crypt Crawler

Um **Action RPG 2D top-down** desenvolvido inteiramente com **HTML5 Canvas** e **JavaScript Vanilla**, sem bibliotecas externas ou *assets* pré-prontos. Toda a renderização — do herói articulado aos inimigos, partículas, iluminação dinâmica, minimapa e interface da loja — é desenhada de forma procedural em tempo real.

🔗 **Jogar online:** [https://gabrieloliver07.github.io/crypt-crawler/](https://gabrieloliver07.github.io/crypt-crawler/)

---

## 🎮 Sobre o Jogo

Em **Crypt Crawler**, você controla um aventureiro dentro de uma masmorra sombria enfrentando hordas crescentes de criaturas. A cada abate, você acumula **moedas automaticamente** e recarrega sua **energia arcana**, podendo alternar entre golpes corpo a corpo, esquivas rápidas (*dash*), explosões mágicas em área e melhorias compradas na **Loja da Cripta** — até enfrentar o **Lorde Necromante** e seus *minions*.

---

## ✨ Funcionalidades Principais

* **Herói Procedural Articulado:** Personagem desenhado em Canvas 2D com capa animada conforme o movimento, passos alternados, escudo lateral, bandana e espada rúnica com arco de corte luminoso.
* **Combate Dinâmico & *Game Feel*:**
  * Ataque de espada em arco com detecção angular e *knockback* físico nos inimigos.
  * **Dash / Esquiva (`Q` ou `K`):** Impulso de alta velocidade com rastro fantasma (*afterimage*) e janela de invulnerabilidade.
  * **Poder Especial em Área (`E` ou `Shift`):** Onda de choque arcana alimentada pela barra de magia (`MP`) que atinge, empurra e causa alto dano em múltiplos inimigos simultaneamente.
* **Progressão, Chefão e Minions:**
  * Inimigos variados (**Slimes** pulsantes e **Esqueletos** mais ágeis).
  * A cada **12 abates**, o nível de dificuldade sobe e invoca o **Lorde Necromante** (com barra de vida dedicada no topo da tela) acompanhado de *minions* rápidos.
* **Economia & Loja da Cripta (`B`):**
  * Moedas somadas automaticamente ao derrotar inimigos (sem necessidade de coletar *drops* no chão).
  * Cristais de cura verdes deixados pelos inimigos derrotados para recuperação tática.
  * Menu de loja interativo (clique ou teclas `1` a `4`) para comprar **Poção de Cura**, **Lâmina Rúnica (+dano)**, **Foco Arcano (+MP máx e regeneração)** e **Onda & Agilidade (+raio do poder e recarga do dash)**.
* **Minimapa & Atmosfera:**
  * Radar tático em tempo real no canto superior direito exibindo herói, inimigos, *minions*, chefão e cristais de cura.
  * Piso de pedra texturizado, círculo rúnico central, tochas nos cantos com brilho oscilante, iluminação radial focada no jogador e *screen shake* nos impactos.

---

## 🕹️ Controles

| Ação | Teclas / Comando |
| :--- | :--- |
| **Movimentação** | `W` `A` `S` `D` ou `Setas direcionais` |
| **Ataque com Espada** | `Espaço` |
| **Dash (Esquiva rápida)** | `Q` ou `K` |
| **Poder Especial em Área** | `E` ou `Shift` |
| **Abrir / Fechar Loja** | `B` (ou botão **Loja (B)** no topo) |
| **Comprar na Loja** | Clique no card ou teclas `1`, `2`, `3`, `4` (`Esc` fecha) |
| **Reiniciar Partida** | `R` (na tela de *Game Over*) |

---

## 🛠️ Passo a Passo da Construção (Evolução Incremental)

O projeto foi estruturado de forma incremental, validando cada camada técnica antes de avançar para a próxima:

1. **Etapa 1 — Estrutura Base & *Game Loop* com `deltaTime`:**
   Configuração do elemento `<canvas>`, gerenciamento de entradas de teclado sem travamento de foco e criação do *loop* principal baseado em `requestAnimationFrame` com cálculo de `deltaTime` para movimentação independente da taxa de atualização do monitor.
2. **Etapa 2 — Combate em Arco & Inteligência Básica de Inimigos:**
   Implementação do ataque direcional com espada (verificação de distância e ângulo), sistema de *knockback* amortecido, *spawn* contínuo pelas bordas da arena e separação física entre inimigos para evitar sobreposição.
3. **Etapa 3 — *Game Feel* (Partículas, *Screen Shake* e Cristais de Cura):**
   Adição de sistema de partículas com decaimento de velocidade/tamanho, tremida de câmera proporcional ao impacto (*screen shake*) e *drops* de cristais de cura com animação flutuante.
4. **Etapa 4 — Sistema de Magia (`MP`), Poder em Área, Moedas e Loja:**
   Criação da barra de magia com regeneração passiva e bônus por acerto, habilidade de onda arcana em área, contabilização automática de moedas por abate e modal funcional da **Loja da Cripta** com atalhos numéricos.
5. **Etapa 5 — Herói Procedural, *Dash*, Minimapa e Chefão com *Minions*:**
   Substituição do marcador simples por um herói articulado com capa e espada detalhada, adição da mecânica de *dash* com rastros fantasmas, implementação do minimapa em tempo real e criação do sistema de escalonamento de dificuldade com o **Lorde Necromante** e invocação periódica de *minions*.
6. **Etapa 6 — Versionamento Git & Deploy no GitHub Pages:**
   Organização do histórico de *commits* no VS Code, documentação técnica no `README.md` e publicação contínua via **GitHub Pages**.

---

## 🚀 Como Executar Localmente

1. Clone este repositório:
   ```bash
   git clone [https://github.com/GabrielOliver07/crypt-crawler.git](https://github.com/GabrielOliver07/crypt-crawler.git)
