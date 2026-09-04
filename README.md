# Barras de Progresso Animadas

<p align="center">
  <img src="./assets/banner.png" alt="Barras de Progresso Animadas" width="100%">
</p>

<p align="center">
  Página com barras de habilidade animadas usando HTML e CSS puro.
</p>

<p align="center">
  <a href="https://arturqueiiroz.github.io/Proa-projeto1-barras-de-progresso-animadas/">
    <img src="https://img.shields.io/badge/Demo-GitHub_Pages-2ea44f?style=for-the-badge&logo=githubpages&logoColor=white" alt="Demo">
  </a>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
</p>

---

## 📖 Sobre o projeto

Este projeto consiste em uma página com barras de habilidade (skill bars) animadas utilizando apenas HTML e CSS. Cada barra representa um nível de proficiê·ªncia em uma tecnologia (HTML, CSS, JavaScript e NodeJS) e anima automaticamente ao carregar a página.

As barras utilizam animaçīĩes CSS com `@keyframes` para criar um efeito visual de preenchimento progressivo, partindo de 0% atĒĀŠŹ a porcentagem definida para cada habilidade.

## ✨ Funcionalidades

- 4 barras de habilidade com porcentagens individuais (HTML 90%, CSS 70%, JavaScript 50%, NodeJS 30%)
- Animaçīĩes de preenchimento automŃĪŅtico ao carregar a página
- Tooltips com as porcentagens sobre cada barra
- Design responsivo e centralizado
- Fonte Poppins importada do Google Fonts
- Efeito visual com cores e bordas arredondadas

## 🛠️ Tecnologias utilizadas

**Front-end**
- HTML5
- CSS3 (com `@keyframes` para animaçīĩes)
- Google Fonts (Poppins)

**Ferramentas**
- Git
- GitHub
- GitHub Pages (deploy)

## 🧠 Como funciona

O projeto utiliza animaçīĩes CSS definidas com `@keyframes` para controlar o comportamento das barras:

```
Carregamento da página
   ↓
CSS aplica animaçīĩo "progress"
   ↓
Barra inicia em width: 0 e opacity: 1
   ↓
Animaçīĩo expande atĒĀŠŹ a largura definida (90%, 70%, 50%, 30%)
   ↓
Barra completa com tooltip da porcentagem
```

Cada barra tem um `animation-delay` diferente para criar um efeito cascata:
- HTML: 0.1s
- CSS: 0.1s
- JavaScript: 0.2s
- NodeJS: 0.3s

## 📂 Estrutura do projeto

```
Proa-projeto1-barras-de-progresso-animadas/
├── css/
│   └── style.css
├── index.html
└── README.md
```

**Principais arquivos:**

| Arquivo | Descriçīĩo |
|---------|------------|
| `index.html` | Estrutura HTML com 4 skill boxes (HTML, CSS, JavaScript, NodeJS) |
| `css/style.css` | Estilizaçīĩo, animaçīĩes @keyframes e responsividade |
| `README.md` | Documentaçīĩo do projeto |

## 🌐 Demonstraçīĩo

[🔗 Acessar aplicaçīĩo](https://arturqueiiroz.github.io/Proa-projeto1-barras-de-progresso-animadas/)

## 🚀 Como executar

1. Clone o repositōrio:
```bash
git clone https://github.com/Arturqueiiroz/Proa-projeto1-barras-de-progresso-animadas.git
```

2. Acesse a pasta do projeto:
```bash
cd Proa-projeto1-barras-de-progresso-animadas
```

3. Abra o arquivo `index.html` em seu navegador:
- Opçīĩo 1: Clique duas vezes no arquivo
- Opçīĩo 2: Use a extensāo "Live Server" do VS Code
- Opçīĩo 3: Arraste o arquivo para uma aba do navegador

Nāo é necessŃĪŅrio servidor ou instalaçīĩo de dependēncias.

## 🎓 Aprendizados

Este projeto permitiu praticar:

- Estruturaçīĩo semāntica com HTML5
- Animaçīĩes CSS com `@keyframes`
- Propriedades de animaçīĩo (delay, duration, ease-in-out)
- Posicionamento absoluto e relativo
- Importaçīĩo de fontes externas (Google Fonts)
- Criaçīĩo de tooltips com CSS puro
- Design responsivo e centralizaçīĩo com Flexbox
- Organizaçīĩo de arquivos CSS em pasta dedicada
- Deploy com GitHub Pages
- Versionamento com Git e GitHub

## 🎓 Contexto acadēmico

Projeto desenvolvido durante minha formaçīĩo em Desenvolvimento de Sistemas no Instituto PROA. Esta atividade teve como objetivo principal a prŃĪŅtica de animaçīĩes CSS e criaçīĩo de elementos visuais dināmicos sem dependēncia de JavaScript, demonstrando que é possĒĀŠŹvel criar efeitos visuais interessantes usando apenas CSS.

## 👨‍💻 Autor

**Artur Queiroz**

Projeto desenvolvido durante minha formaçīĩo em Desenvolvimento de Sistemas, como atividade prŃĪŅtica no Instituto PROA.

[![GitHub](https://img.shields.io/badge/GitHub-Arturqueiiroz-181717?style=for-the-badge&logo=github)](https://github.com/Arturqueiiroz)

---

## 📝 Sugestōes para melhorias

Para deixar o projeto ainda mais completo, vocē pode adicionar:

1. **Imagens do projeto** na pasta `assets/`:
   ```
   assets/
   ├── banner.png
   └── screenshot-home.png
   ```

2. **Mais habilidades**: Adicionar novas skill boxes para outras tecnologias

3. **Personalizaçīĩo de cores**: Criar variaçīĩes de cor para cada barra

4. **Licençīĩa**: Adicionar um arquivo `LICENSE` ao repositōrio
