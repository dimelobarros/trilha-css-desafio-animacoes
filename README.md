# HBO Max — CSS Animations

### Projeto Front-end | HTML e CSS

Projeto desenvolvido como desafio prático de **HTML e CSS**, com foco na aplicação de animações, transições, transformações e efeitos de interação em uma interface inspirada na HBO Max.

O projeto faz parte da minha formação complementar em desenvolvimento Front-end pela **DIO** e foi utilizado para consolidar conhecimentos relacionados a **CSS Animations, Transitions, Transform, Hover Effects, Flexbox, CSS Grid e organização visual de interfaces**.

🌐 **[Ver projeto online](https://dimelobarros.github.io/trilha-css-desafio-animacoes/)**

## Demonstração

### Página inicial

![HBO Max - página inicial](docs/screenshots/hbo-home.png)

### Efeito 3D nos planos

![HBO Max - interação em perspectiva nos planos](docs/screenshots/hbo-planos-hover.png)

### Hover nos cards de conteúdo

![HBO Max - efeito de hover nos cards de conteúdo](docs/screenshots/hbo-conteudos-hover.png)

---

## Sobre o projeto

A aplicação reproduz, para fins educacionais, elementos visuais de uma plataforma de streaming inspirada na HBO Max.

O projeto possui duas páginas principais:

```text
index.html
signin.html
```

A página inicial apresenta:

- navegação superior;
- seção promocional;
- canais e marcas em destaque;
- chamada para assinatura;
- planos;
- cards de conteúdo;
- efeitos de interação;
- rodapé com links e redes sociais.

A página de login apresenta:

- formulário de acesso;
- campo de e-mail;
- campo de senha;
- validação visual;
- botão de entrada;
- link de recuperação de senha.

O foco principal do desafio está nos recursos visuais construídos exclusivamente com CSS.

---

## Objetivos do projeto

O desenvolvimento deste projeto teve como objetivo praticar:

- HTML semântico;
- organização de layouts;
- estilização com CSS;
- variáveis CSS;
- Flexbox;
- CSS Grid;
- animações com `@keyframes`;
- transições;
- transformações;
- efeitos de hover;
- perspectiva 3D;
- rotação de elementos;
- alteração dinâmica de imagens com CSS;
- estilização de formulários;
- pseudo-classes;
- organização de uma interface com múltiplas seções.

---

## Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| HTML5 | Estrutura das páginas |
| CSS3 | Estilização e efeitos visuais |
| Flexbox | Alinhamento e distribuição |
| CSS Grid | Organização de conteúdos |
| CSS Animations | Animações da interface |
| CSS Transitions | Suavização de interações |
| CSS Transform | Escala e rotação de elementos |
| CSS Variables | Centralização de valores reutilizados |

O projeto foi desenvolvido sem frameworks JavaScript.

---

## Estrutura do projeto

```text
trilha-css-desafio-animacoes/
│
├── assets/
│   ├── css/
│   │   └── styles.css
│   │
│   └── img/
│       └── imagens utilizadas pela interface
│
├── index.html
└── signin.html
```

---

## Página inicial

O arquivo:

```text
index.html
```

representa a página principal da aplicação.

Sua estrutura é dividida em quatro grandes áreas:

```text
Header
   ↓
Apresentação
   ↓
Planos
   ↓
Conteúdos
   ↓
Footer
```

---

## Header

O cabeçalho permanece no topo da interface e contém:

- logotipo;
- link para login;
- chamada para assinatura.

O posicionamento utiliza:

```css
position: sticky;
top: 0;
```

permitindo manter a navegação disponível durante a rolagem da página.

---

## Seção de apresentação

A primeira área da página reúne diferentes marcas e canais relacionados ao conteúdo apresentado na interface.

Entre os elementos estão:

```text
HBO
DC
Warner Bros.
Cartoon Network
Max Originals
```

A seção também possui:

- chamada principal;
- valor promocional;
- divisor visual;
- botão de assinatura.

---

## Gradiente animado

Um dos principais efeitos do projeto está no fundo da seção inicial.

A interface utiliza um gradiente com múltiplas cores:

```css
background: linear-gradient(
  -45deg,
  #56125b,
  #0f0f10,
  #271e6e
);
```

O tamanho do background é ampliado:

```css
background-size: 400% 400%;
```

e sua posição é modificada por uma animação CSS.

Conceitualmente:

```text
Gradiente
   ↓
Alteração da posição
   ↓
Movimento contínuo
   ↓
Fundo animado
```

---

## CSS Animations

O projeto utiliza `@keyframes` para criar animações sem necessidade de JavaScript.

Entre os efeitos presentes estão:

- movimento do gradiente;
- animação do botão principal;
- mudanças visuais contínuas;
- interação combinada com transformações.

Esses recursos demonstram como propriedades CSS podem produzir movimento e feedback visual diretamente no navegador.

---

## Botões animados

O principal botão de assinatura utiliza:

- background em gradiente;
- transição;
- transformação;
- mudança de posição do background;
- outline;
- animação contínua.

No hover, o elemento recebe:

```css
transform: scale(1.05);
```

produzindo um aumento suave.

A combinação de:

```text
transition
+
transform
+
background-position
+
outline
```

gera um feedback visual durante a interação.

---

## Planos de assinatura

A seção de planos apresenta dois cards:

```text
Mobile
Multitelas
```

Cada card contém:

- nome do plano;
- preço;
- lista de benefícios;
- botão de seleção.

---

## Perspectiva 3D

Uma das técnicas mais interessantes do projeto é a utilização de perspectiva nos cards.

O container utiliza:

```css
perspective: 2000px;
perspective-origin: top;
```

Quando um dos cards recebe hover, o outro pode ser rotacionado utilizando:

```css
transform: rotateY(...);
```

Isso cria um efeito visual tridimensional.

---

## Uso de :has()

O projeto também experimenta a pseudo-classe relacional:

```css
:has()
```

Ela permite alterar um card de acordo com o estado de hover de outro elemento.

Exemplo da lógica:

```text
Hover no Card 1
       ↓
Container identifica o estado
       ↓
Card 2 recebe rotateY()
```

e o comportamento inverso ocorre quando o segundo card recebe hover.

Esse recurso permite criar interação entre elementos utilizando somente CSS.

---

## Cards de conteúdo

A seção:

```text
Descubra novos universos
```

possui cards relacionados a diferentes marcas e conteúdos.

Entre eles estão:

- HBO;
- Max Originals;
- DC;
- Warner Bros.;
- Cartoon Network;
- UEFA Champions League.

A organização utiliza CSS Grid:

```css
grid-template-columns: repeat(3, 1fr);
```

---

## Troca de imagens com CSS

Os cards também possuem um efeito visual no hover.

Quando o usuário posiciona o cursor sobre um card:

1. o elemento aumenta levemente;
2. uma borda colorida é aplicada;
3. a imagem original reduz sua opacidade;
4. uma nova imagem é exibida como background.

O efeito utiliza propriedades como:

```css
transform: scale(1.05);
border;
opacity;
background-image;
transition;
```

A alteração ocorre inteiramente por CSS.

---

## Transitions

Diversos componentes utilizam:

```css
transition
```

para suavizar mudanças de estado.

As transições são aplicadas em elementos como:

- botões;
- cards;
- imagens;
- links;
- transformações.

Em vez de uma mudança visual instantânea, o navegador cria uma progressão entre os estados.

---

## Página de login

O arquivo:

```text
signin.html
```

implementa uma interface de autenticação apenas no nível visual.

O formulário possui:

```text
E-mail
Senha
Botão Entrar
Link "Esqueceu a senha?"
```

O campo de senha utiliza uma restrição mínima:

```html
minlength="8"
```

O projeto não implementa autenticação real ou comunicação com servidor.

Seu objetivo é reproduzir e estilizar a interface de login.

---

## Validação visual do formulário

O CSS utiliza:

```css
.login__field:invalid
```

para modificar a aparência de campos inválidos.

Essa técnica demonstra o uso de pseudo-classes HTML/CSS para fornecer feedback visual ao usuário sem JavaScript.

---

## Variáveis CSS

O projeto centraliza diferentes configurações no seletor:

```css
:root
```

Entre as variáveis estão valores para:

```text
Fontes
Cores
Espaçamentos
Altura do header
Gradientes
Backgrounds
Campos do formulário
Estados de erro
```

Exemplo:

```css
:root {
  --primary-color: #020228;
  --secondary-color: #ff00e5;
  --tertiary-color: #b535f6;

  --text-color: #fff;
  --link-color: #9e86ff;
}
```

Essa abordagem facilita manutenção e reaproveitamento de valores ao longo da folha de estilos.

---

## Tipografia

O projeto utiliza fontes externas do Google Fonts:

```text
Quicksand
Raleway
```

As famílias são centralizadas em variáveis CSS e aplicadas de acordo com a função de cada elemento na interface.

---

## Conceitos de CSS praticados

### Animations

Criação de movimento por meio de `@keyframes`.

### Transitions

Suavização entre diferentes estados visuais.

### Transform

Aplicação de operações como:

```text
scale()
rotateY()
```

### Perspective

Criação de profundidade visual para transformações tridimensionais.

### Hover

Interações disparadas pela posição do cursor.

### :has()

Seleção de elementos com base no estado ou presença de elementos relacionados.

### Pseudo-classes

Uso de estados como:

```css
:hover
:invalid
```

### CSS Grid

Organização de múltiplos cards em uma grade.

### Flexbox

Alinhamento e distribuição dos elementos da interface.

---

## Executando o projeto

Clone o repositório:

```bash
git clone https://github.com/dimelobarros/trilha-css-desafio-animacoes.git
```

Entre no diretório:

```bash
cd trilha-css-desafio-animacoes
```

Abra:

```text
index.html
```

em um navegador.

Para visualizar a página de login:

```text
signin.html
```

Também é possível executar o projeto utilizando uma extensão como **Live Server** no Visual Studio Code.

---

## Projeto educacional

Este projeto foi desenvolvido como parte da minha formação complementar na **DIO**, no desafio relacionado à criação de uma página inspirada na HBO Max utilizando recursos de HTML e CSS.

O objetivo é exclusivamente educacional, voltado ao estudo e à prática de desenvolvimento Front-end.

As marcas, nomes, imagens e referências à HBO Max, Warner Bros., DC, Cartoon Network e demais propriedades presentes na interface pertencem aos seus respectivos titulares e são utilizadas neste projeto somente como referência para estudo.

---

## Aprendizados

O desenvolvimento deste projeto permitiu consolidar conhecimentos relacionados a:

- HTML;
- CSS;
- desenvolvimento Front-end;
- animações CSS;
- transições;
- transformações;
- perspectiva 3D;
- pseudo-classes;
- `:has()`;
- Flexbox;
- CSS Grid;
- formulários;
- variáveis CSS;
- efeitos de hover;
- organização de interfaces;
- Git e GitHub.

---

## Possíveis evoluções

Como projeto de estudos, futuras melhorias podem incluir:

- aprimoramento da responsividade;
- melhoria da acessibilidade;
- revisão dos textos alternativos das imagens;
- melhorias na semântica HTML;
- validações adicionais do formulário;
- implementação de autenticação real em outro contexto de estudo;
- otimização dos assets;
- publicação de uma demonstração online.

---

## Status

**Projeto educacional concluído.**

O repositório permanece disponível como demonstração prática dos estudos de **CSS Animations, Transitions e Transformations**.

---

## Autor

**Diego de Melo**

Desenvolvedor Full Stack Júnior

**Stack:**  
JavaScript • TypeScript • React • Next.js • Node.js • PostgreSQL

**LinkedIn:**  
[Diego de Melo](https://br.linkedin.com/in/diego-de-melo-0a02b739b)

**GitHub:**  
[@dimelobarros](https://github.com/dimelobarros)

---

### HTML • CSS • Animations • Transitions • Transform
