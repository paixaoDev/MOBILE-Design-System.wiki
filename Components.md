Components are reusable pieces of code within your system and they serve as building blocks of an interface. Thus, a component has characteristics such as: reusability, flexibility, consistency, and modularity.

## Cards

### Card Exhibition (_ver. 1.0.0_)
Card generally used in carousels, it can contain an image, as well as a color and descriptive text.

<img width="300" alt="Captura de Tela 2024-06-11 às 12 45 24" src="https://github.com/paixaoDev/MOBILE-Design-System/assets/58302592/3b60d7e9-db8a-4f5a-a0a5-3e05877db2b5">

**Component body**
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
All fields in this component are optional, and it is open so that it can be modified according to the project's needs, but it is advisable to check whether there is already another component that meets the project's needs before making any changes.

**Accessibility**    
If there is an image on the card, it must contain the **imageContentDescription**, which will be read together with the text (**description**) if it is used.

### Card TitleSubTitle (_ver 1.0.0_)
Card used to display a title and subtitle, it contains an enum class **TitleSize** used to set the size of the texts.

<img width="390" alt="Captura de Tela 2024-06-11 às 12 47 12" src="https://github.com/paixaoDev/MOBILE-Design-System/assets/58302592/6f033f36-198c-4fb0-882a-190f6d16e68e">

**Component body**
```
fun TitleSubTitle(
    title: String,
    description: String,
    size: TitleSize,
    titleColor: Color,
    descriptionColor: Color,
    titleSmallStyle: TextStyle,
    titleMediumStyle: TextStyle,
    titleLargeStyle: TextStyle,
    subtitleSmallStyle: TextStyle,
    subtitleMediumStyle: TextStyle,
    subtitleLargeStyle: TextStyle,
)
```

All fields in this component are optional except **title** which must be set, and it is open so that it can be modified according to the project's needs, but it is advisable to check if there is not already another component that meets the project's needs before making any changes.

**Enum body**
```
enum class TitleSize {
    Small,
    Medium,
    Large
}
```

**Accessibility**   
The component will be read by the text sequence when there is **title** and **description**

