# Select User Role UI - Vue.js Challenge

![Vue.js](https://img.shields.io/badge/vuejs-%2335495e.svg?style=for-the-badge&logo=vuedotjs&logoColor=%234FC08D)
![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white)
<!-- ![Vercel](https://img.shields.io/badge/vercel-%23000000.svg?style=for-the-badge&logo=vercel&logoColor=white) -->

Este projeto é uma solução para o desafio de interface "Select User Role" da plataforma **WebDev Daily**. A aplicação permite que os usuários selecionem um cargo (Role) entre diferentes opções, apresentando estados ativos dinâmicos e lógica de validação para prosseguir em um formulário.

![Demo do Projeto](./demo-project.png)

## 🚀 Tecnologias Utilizadas

*   **Vue.js 3** (Composition API)
*   **TypeScript** para tipagem estática
*   **Tailwind CSS** para estilização utilitária
*   **Vite** como ferramenta de build e servidor de desenvolvimento
*   **Google Fonts** (Fonte Poppins)

## ✨ Funcionalidades

*   **Seleção Dinâmica de Cargos:** Os usuários podem clicar em um card (UI/UX Designer, Web Developer ou Graphic Designer) para selecioná-lo.
*   **Estado Ativo (Toggle):** Ao selecionar um card, ele recebe uma borda destacada e sombra. Se o usuário clicar novamente no cargo já selecionado, ele volta ao estado inativo.
*   **Botão "Next" Inteligente:** O botão de próxima etapa permanece desabilitado e com estilo visual alterado (cor cinza/slate) até que pelo menos um cargo seja selecionado.
*   **Componentização:** A interface foi construída utilizando componentes reutilizáveis como `RoleCard.vue` e `BaseButton.vue`.
*   **Layout Responsivo:** Desenvolvido com foco em precisão de design (pixel-perfect) utilizando referências do Figma.

## 📦 Componentes Principais

*   **`RoleCard.vue`**: Gerencia a exibição da imagem e título do cargo, além de receber propriedades para controlar o estado ativo via props.
*   **`BaseButton.vue`**: Um componente de botão flexível que utiliza **slots** para conteúdo personalizado e aceita propriedades como `label` e `disabled`.

## 🛠️ Instalação e Execução

Para rodar este projeto localmente, siga os passos abaixo:

1.  **Clone o repositório:**
    ```bash
    git clone https://github.com/leoziondev/challenge-vue-select-user-ui.git
    ```

2.  **Instale as dependências:**
    ```bash
    npm install
    ```

3.  **Inicie o servidor de desenvolvimento:**
    ```bash
    npm run dev
    ```

4.  **Configuração do Tailwind:** Certifique-se de que o arquivo `tailwind.config.js` está configurado para ler os caminhos do template e as cores personalizadas (Alto e Turquoise) conforme definido no projeto.

## 🎨 Personalização de Design

O projeto utiliza uma paleta de cores personalizada estendida no tema do Tailwind para incluir tons específicos como:
*   **Sllate:** Utilizado para backgrounds e estados desabilitados.
*   **Teal:** Utilizado para destaques de seleção e estados ativos do botão.

A fonte principal **Poppins** foi integrada via Google Fonts e configurada globalmente no CSS do projeto.

---

**Créditos:** Desafio original proposto por **John Komarnicki** no canal do YouTube e plataforma **WebDev Daily**.