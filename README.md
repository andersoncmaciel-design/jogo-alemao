# ✒️ GEIST :: Sabedoria Germânica — Desafio de Alemão

Um jogo web interativo e educativo desenvolvido para ensinar e praticar o idioma alemão por meio de citações célebres de grandes filósofos, escritores e cientistas germânicos. O jogador lê a tradução em português e deve reconstruir a frase original em alemão organizando as palavras embaralhadas.

---

## ✨ Funcionalidades

- **Acervo Filosófico e Literário:** Cerca de 100 citações selecionadas de grandes pensadores de língua alemã, incluindo Friedrich Nietzsche, Immanuel Kant, Arthur Schopenhauer, Johann Wolfgang von Goethe, Albert Einstein, Franz Kafka, Hannah Arendt, Karl Marx, entre outros.
- **Mecânica de Construção de Frases:** Sistema interativo de cliques para mover palavras entre o banco de opções embaralhadas e a área de resposta (estilo *Duolingo*).
- **Feedback Imediato:** Validação instantânea da resposta, exibindo a frase correta em alemão caso o usuário erre.
- **Sistema de Progresso e Pontuação:** Acompanhamento em tempo real da questão atual (`Pergunta X / Total`) e da pontuação acumulada.
- **Design Temático e Responsivo:** Interface inspirada na estética clássica filosófica (tons escuros, dourado e tipografia serifada com *Cinzel* e *Playfair Display*), totalmente adaptada para desktop e dispositivos móveis.
- **Zero Dependências Externas:** Aplicação *standalone* contida em um único arquivo HTML, sem necessidade de back-end ou ferramentas de build.

---

## 🛠️ Tecnologias Utilizadas

- **HTML5** — Estrutura semântica da aplicação.
- **CSS3 (Custom Properties, Flexbox & Animations)** — Estilização temática personalizada e responsividade.
- **JavaScript (Vanilla JS)** — Lógica de embaralhamento (*Fisher-Yates Shuffle*), manipulação dinâmica do DOM e controle de estado do quiz.
- **Google Fonts** — Fontes `Cinzel`, `Playfair Display` e `Raleway`.

---

## 🎮 Como Jogar

1. Leia a citação em **português** e observe o nome do autor exibido no quadro superior.
2. Clique nas palavras em **alemão** na área *"Opções de Palavras"* na ordem correta para formar a frase original.
3. Caso mude de ideia, clique em qualquer palavra na área *"Sua Resposta em Alemão"* para devolvê-la às opções, ou clique em **↺ Limpar** para recomeçar a frase atual.
4. Clique em **✓ Verificar** para conferir se a estrutura gramatical e a ordem das palavras estão corretas.
5. Clique em **➔ Próxima** para avançar para o próximo desafio.

---

## 🚀 Como Executar o Projeto

Como o projeto é totalmente *client-side* e não requer instalação de pacotes:

1. **Clone o repositório** (ou baixe o arquivo HTML):
   ```bash
   git clone [https://github.com/seu-usuario/geist-sabedoria-germanica.git](https://github.com/seu-usuario/geist-sabedoria-germanica.git)
