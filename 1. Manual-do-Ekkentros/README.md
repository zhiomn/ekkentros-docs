# Manual do Ekkentros

*O guia definitivo da arquitetura.*

---

### 👶 Para Iniciantes: A Caixa de LEGO
Imagine que a maioria dos sites são 'Casas de Boneca' pré-montadas. O Ekkentros é uma caixa de **LEGO**. Nós não temos casas prontas, temos tijolos (Átomos). Se uma peça quebrar, trocamos apenas ela, sem derrubar a casa toda. É um sistema feito para ser montado, desmontado e remontado para sempre.

### 🏗️ Para Arquitetos: Atomicidade & Resiliência
Este sistema opera sobre uma arquitetura **Flat-File** (sem banco de dados SQL) e **Component-Based**. O Core é agnóstico ao conteúdo ('Hollow Bamboo'), servindo apenas como um interpretador de configurações JSON e renderizador de componentes PHP isolados.

> **INFO:** Use a árvore ao lado para navegar pelos módulos específicos.

