> 
> Pressable like Button:- 
  - Four types, onPress, onPressIn, onPressOut,OnLongPress
> Modal is like a alertViewController, it cover full screen, we need to costomise and do operations.
  - visibility:- true or false
  - animationType :- fade, none and slid
  - transparent:-  true or false
    - above are property of Modal
> React Native Button doesn't have more style.
  - TouchableHighlight and TouchableOpacity can be used like Button
  - Radio Button :- TouchableOpacity  
> Responsive UI with Flex
   - 
> Hooks
  - all activity can be done with the help of hooks, that will work in functional components
  - `useState` here `use` is Hooks, that is only works on functional components not on class components.
  - Hooks available in 16.8 version
  - Where can be used Hooks
    - State, Life Cycle of Method, Content API, Ref and Memo, Much more, We can make custom Hooks also.
  - useEffect :- This will called every stateUpdate, to restrict this useEffect hook,pass [] array.
  - ComponentDidUpdate = [count]:- only for class components,  
  - componentDidMount = [] 
  - normal useEffect, not work on unmount.
> Life Cycle methods
   - life cycle phas
     - Mounting
     - Update
     - Unmounting

> Class inherite from component and it most use `render` to for component then it return.
  - Const and let cann't be used in side class.
  - `this` can be used in side the class
  - function component can be used but class component is very useful and recommendeed.
  - If you want state inside class, need constructor with super() function, this has also state variable.
  - `setState` is default function in `class`.
> SectionList/Data it means `array of array` we can use section default feature in the component.

> Dynamic Grid
   - Flex can acquire all available spaces
   - FlexDirection can set direction for Grid
   -  FlexWarp can wrap text/grid in next line
   - 
> `FlatList` for list tableview to show list.
   - Map Function, flat list we can add header, footer , manage very efficient, but map function cann't do it smooth.
   - FlatList we can use lazy loadig, 
> Button doesn't have style, secureText, ternery operator like <View>{display ? <Viw></View> : null}</View>
# Points Learned
   - View
   - Text
   - StyleSheet
   - useState
   - InputText
   - FlatList
   - Modal
   - Map
   - TouchableHighlight
   - TouchableOpaque
   - Radio Button
   - Status Bar
   - Platform OS Check 

> style = styleSheet.create ({}) this will create `internal style`

> <Text style> this is called inline Stype. {{double object}}
 
> Parent to child data pass, child to parent data pass is possible in React Native. Lifting up state. 
  - We can't send state to another component .

> Props = Properties, in react Native.
  - Props are argument, parameter of the components to pass in between, 
> State Data cann't be share to other components.

> `useState` this is called hook in react native, where ever you find use..., that is called hook.

# Types of component
  - Functional
  - Class based
  
> When you update a variable `component` not rerender.

> you cannot use state out side of component.

> When you update a `state` component rerender.

> Comment in React native is {/**/}
> js file replace with tsx in latest version that 0.74
# Installation Process.
1. first Install
    - Chocoloty
    - choco install -y nodejs-lts microsoft-openjdk17
    - Commands, java -version`, `node -v`
    - Install SDK Components
    - Set Enviroment variable
    - Install NPM
    - Install react-native @0.74.3
    -  npx react-native run-android
    - 
