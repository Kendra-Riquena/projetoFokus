# Fokus

O **Fokus** é uma aplicação web desenvolvida para auxiliar na produtividade e gerenciamento de tempo, baseada na popular técnica **Pomodoro**. O projeto permite que o usuário alterne entre períodos de foco intenso e pausas, além de gerenciar uma lista de tarefas prioritárias.

## 🍅 Funcionalidades

*   **Temporizador Pomodoro:** Contagem regressiva ajustável para períodos de Foco (25min), Descanso Curto (5min) e Descanso Longo (15min).
*   **Lista de Tarefas (CRUD):** Funcionalidade completa para adicionar, editar, listar e remover tarefas.
*   **Integração Visual e Sonora:** O ambiente muda de cor e imagem conforme o contexto, acompanhado de música ambiente opcional e sons de notificação.
*   **Persistência:** As tarefas não são perdidas ao fechar o navegador.

## 💻 Tecnologias e Conceitos de JavaScript Utilizados

Este projeto foca no uso de **JavaScript Vanilla** (puro) para manipulação dinâmica da página e lógica de negócios. Os principais conceitos aplicados foram:

### Manipulação do DOM e Eventos
*   Seleção de elementos com `querySelector` e `querySelectorAll`.
*   Alteração dinâmica de atributos (`setAttribute`) para mudar imagens e ícones.
*   Manipulação de classes CSS (`classList.add`, `remove`, `toggle`) para estados ativos e estilos de contexto.
*   Criação de elementos HTML via JavaScript (`createElement`, `append`) para renderizar a lista de tarefas.
*   Escuta de eventos de interação (`click`, `change`, `submit`).

### Armazenamento e Dados
*   **localStorage:** Utilização da API do navegador para persistir a lista de tarefas (`setItem`, `getItem`), convertendo dados complexos com `JSON.stringify()` e `JSON.parse()`.
*   **Arrays:** Manipulação de dados usando métodos como `forEach`, `push`, `filter` e `map`.

### APIs do Navegador e Lógica
*   **Objeto Audio:** Controle de reprodução de mídia (`play()`, `pause()`, propriedade `loop`) para música de fundo e efeitos sonoros.
*   **Temporização:** Uso de `setInterval` e `clearInterval` para a lógica do cronômetro.
*   **CustomEvents:** Criação e despacho de eventos personalizados (ex: `FocoFinalizado`) para comunicar o fim do temporizador com o sistema de tarefas.
