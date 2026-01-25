# Font Awesome Icons

Como usar ícones do Font Awesome com a tag `<i>` e por que isso importa.

## Instalação

Adicione o CSS no `<head>`:

```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
```

## Uso

```html
<i class="fa-solid fa-heart"></i>
```

- `fa-solid`, `fa-regular` ou `fa-brands` define o estilo
- `fa-heart` define o ícone

Todos os ícones estão em [fontawesome.com/icons](https://fontawesome.com/icons).

## Por que a tag `<i>`?

O Font Awesome usa `<i>` por convenção: é curta e fácil de reconhecer no código. O ícone em si vem do CSS, que desenha o símbolo usando uma fonte.

## Por que isso importa

Ícones ajudam o usuário a entender a interface mais rápido, mas o leitor de tela não sabe o que eles significam.

- Ícone ao lado de texto: use `aria-hidden="true"`
- Ícone sozinho em um botão: coloque `aria-label` no botão

## Exercício

Monte uma barra de navegação com os ícones de início, perfil e configurações, seguindo as regras de acessibilidade.
