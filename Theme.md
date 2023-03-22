# Theme 🎨
The Theme folder, at the root of project, includes a nice kit for building and maintaining the UI of application. It helps with variables and reusable classes to create harmony between application screens.

## How to use ❓
The boilerplate provides a custom hook called useTheme and you can use it like the example bellow:
```
import { useTheme } from '@/Hooks'

const Brand = ({ height = 200, width = 200, mode = 'contain' }) => {
  const {
    Common,
    Fonts,
    Gutters,
    Images,
    Layout,
    Colors,
    NavigationColors,
    FontSize,
    MetricsSizes,
  } = useTheme() // <- custom hook

  return (
    <View style={{ height, width }}>
      <Image style={Layout.fullSize} source={Images.logo} resizeMode={mode} />
    </View>
  )
}
```

## Variables
The first file is the variables one. It contains 3 groups of variables :

- 🎨 Colors : defines global colors of the graphical charter,
```
    export const Colors = {
      transparent: 'rgba(0,0,0,0)',
      inputBackground: '#FFFFFF',
      white: '#ffffff',
      text: '#212529',
      primary: '#E14032',
      success: '#28a745',
      error: '#dc3545',
    }
```
- 🎨 NavigationColors : defines global colors of the react navigation theme,
```
   export const NavigationColors = {
      primary: Colors.primary, // The primary color of the app used to tint various elements. Usually you'll want to use your brand color for this.
      // background: '', The color of various backgrounds, such as background color for the screens
      // card: '', The background color of card-like elements, such as headers, tab bars etc.
      // text: '', The text color of various elements
      // border: '', The color of borders, e.g. header border, tab bar border etc
      // notification: '', The color of Tab Navigator badge
    }
```

- 🔠 FontSize : defines sizes for your text guidelines. These variables are used in the file [Font](https://thecodingmachine.github.io/react-native-boilerplate/docs/Theme#font-) described down below.
```
    export const FontSize = {
      small: 12,
      regular: 14,
      large: 18,
    }
```
- ✂️ MetricsSizes : defines metrics sizes of your guidelines. These variables are used by [Gutters](https://thecodingmachine.github.io/react-native-boilerplate/docs/Theme#gutters-%EF%B8%8F) to create generic spaces for all your application,
```
    const tiny = 5 // 10
    const small = tiny * 2 // 10
    const regular = tiny * 3 // 15
    const large = regular * 2 // 30
    export const MetricsSizes = {
        tiny,
        small,
        regular,
        large,
    }
```

## Common
The Common defines global style. It helps keeping the style at one place and avoid stylesheets everywhere in the code. For example you can defines style for buttons, inputs, background like this :
```
    export default function ({ Colors }) {
      return StyleSheet.create({
        button: {
          backgroundColor: Colors.primary,
        },
        backgroundPrimary: {
          backgroundColor: Colors.primary,
        },
        backgroundReset: {
          backgroundColor: Colors.transparent,
        },
        textInput: {
          borderWidth: 1,
          borderColor: Colors.text,
          backgroundColor: Colors.inputBackground,
          color: Colors.text,
          minHeight: 50,
          textAlign: 'center',
          marginTop: 10,
          marginBottom: 10,
        },
      })
    }
```

## Font 🔤
The Font presets some text classes using the [FontSize](https://thecodingmachine.github.io/react-native-boilerplate/docs/Theme#variables) variables. It provides these classes:

- textSmall
   - It applies a fontSize: FontSize.small on the element and apply the text color

- textRegular
   - It applies a fontSize: FontSize.regular on the element and apply the text color

- textLarge
   - It applies a fontSize: FontSize.large on the element and apply the text color

- titleSmall
   - It applies a fontSize: FontSize.small * 2, fontWeight: 'bold' on the element and apply the text color

- titleRegular
   - It applies a fontSize: FontSize.regular * 2, fontWeight: 'bold' on the element and apply the text color

- titleLarge
   - It applies a fontSize: FontSize.large * 2, fontWeight: 'bold' on the element and apply the text color

- textCenter
   - Centers a text horizontally.

- textJustify
   - Justifies a paragraph.

- textLeft
   - Aligns text on the left side of his parent.

- textRight
   - Align text on the right side of his parent.

## Gutters ✂️
Gutters is a classes generator. It builds from [MetricsSizes](https://thecodingmachine.github.io/react-native-boilerplate/docs/Theme#variables) variables all associated gutters. It generates, for each MetricsSize variables, classes like this :
```
    [size][direction][op]: {
        [op][direction]: [value]
    }
```
Where :

- [size]: is the key of the variable included in MetricsSizes ('small' for example)
- [direction]: can be ['Bottom','Top','Right','Left','Horizontal','Vertical']
- [op]: can be ['Margin', 'Padding']
- [value]: is the value of the [size]

For example, for the metricsSize small, the Gutters file provides these classes :
```
smallBottomMargin, smallTopMargin, smallRightMargin, smallLeftMargin, smallVerticalMargin, smallHorizontalMargin
```

and
```
smallBottomPadding, smallTopPadding, smallRightPadding, smallLeftPadding, smallVerticalPadding, smallHorizontalPadding
```

## Images 🖼
This files includes all images used in the application. To use it, you only have to import the image like below
```
export default function () {
  return {
    logo: require('@/Assets/Images/TOM.png'),
  }
}
```
Then you can use your image like this :
```
const myComponent = () => {
    const { Images } = useTheme()
    return <Image source={Images.logo} />
}
```

## Layout
The Layout file gives basic stylesheets classes to create layout and align elements.

- Column layout ⬇️
- Row layout ➡️
- Default layout 🃏
- Size layout 📏
- Operation layout 🧮