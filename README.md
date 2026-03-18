# Projeto Galeria Android (Jetpack Compose)

Este é um projeto Android moderno desenvolvido em **Kotlin** utilizando o toolkit **Jetpack Compose**. O aplicativo consiste em um fluxo simples de autenticação (Login) seguido por uma visualização de galeria de imagens com interatividade.

## 🚀 Funcionalidades

- **Tela de Login**: Interface limpa com campos de usuário e senha (com máscara de segurança).
- **Navegação Dinâmica**: Passagem de parâmetros entre telas (o nome digitado no login é exibido na galeria).
- **Galeria em Grid**: Exibição de itens em um layout de grade (`LazyVerticalGrid`).
- **Interatividade**: Sistema de "Curtir" (Like) funcional que atualiza o estado individual de cada card.
- **Design System**: Implementação baseada em **Material Design 3**.

## 🛠️ Tecnologias Utilizadas

- [Kotlin](https://kotlinlang.org/) - Linguagem de programação.
- [Jetpack Compose](https://developer.android.com/jetpack/compose) - Toolkit moderno para construção de UI nativa.
- [Compose Navigation](https://developer.android.com/jetpack/compose/navigation) - Biblioteca para navegação entre telas.
- [Material 3](https://m3.material.io/) - Última versão do sistema de design do Google.

## 📸 Demonstração das Telas

1. **Login**: O usuário insere seu nome e clica em entrar.
2. **Gallery**: Exibe uma saudação personalizada "Olá, [nome]!" e uma lista de cards com imagem, título e botão de favorito.

## ⚙️ Como executar o projeto

1. Certifique-se de ter o **Android Studio (versão Ladybug ou superior)** instalado.
2. Clone este repositório ou copie os arquivos para um novo projeto.
3. **Importante**: Certifique-se de que as imagens utilizadas (`imagem1`, `imagem2`, etc.) estejam presentes na pasta:
   `app/src/main/res/drawable/`
4. Sincronize o projeto com o Gradle.
5. Execute em um Emulador ou dispositivo físico com API 24+.

## 📝 Estrutura de Código

- `MainActivity.kt`: Contém a lógica de navegação e as funções principais de UI.
- `GalleryItem`: Data class que define a estrutura de dados das imagens.
- `AppNavigation`: Gerencia as rotas e argumentos do NavHost.

---
Desenvolvido como parte do aprendizado de desenvolvimento Android nativo.
