Componentes são partes de código reutilizáveis dentro do seu sistema e eles servem como blocos de construção de uma interface. Assim, um componente tem características como: reutilização, flexibilidade, consistência e modularidade.

# Componentes

## Text

## Icons

## Buttons

## Cards

### Card Exhibition (ver. 1.0.0)
Card usado geralmente em carrossel, ele pode conter uma imagem, assim como uma cor e um texto descritivo.   
<img width="300" alt="Captura de Tela 2024-06-11 às 12 45 24" src="https://github.com/paixaoDev/MOBILE-Design-System/assets/58302592/3b60d7e9-db8a-4f5a-a0a5-3e05877db2b5">

#### Corpo do component
```
fun CardExhibition(
    image: Painter?,
    imageContentDescription: String,
    description: String,
    enabled: Boolean,
    cardWidth: Dp,
    cardHeight: Dp,
    descriptionTextColor: Color,
    disabledDescriptionTextColor: Color,
    backgroundColor: Color,
    disabledColor: Color,
    onClick: () -> Unit
)
```
Todos os campos desse componente são opcionais, assim como ele é aberto para que possa ser modificado de acordo com a necessidade do projeto, mas é aconselhado verificar se já não existe outro componente atendendo a necessidade do projeto antes de fazer qualquer mudança.

#### Acessibilidade
Caso tenha uma imagem o card devera conter junto o **imageContentDescription**, que sera lido junto com o texto (**description**) caso ele seja utilizado.

