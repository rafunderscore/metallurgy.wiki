```swift
class Showcase: Identifiable, ObservableObject {
    var id = UUID()
    let name: String
    let time: Bool
    let size: Bool
    let bounding: Bool
    let function: String
    let category: Categories
    @Published var arguments: [Argument]
}
```

#### Name `[name: String]`

This will hold the name of the shader. This will be used to display the name of the shader in the list view and the title of the shader in the detail view.

#### Time `[time: Bool]`

This will hold whether or not the shader should have a time argument. If the shader should have a time argument, set this to true. If the shader should not have a time argument, set this to false.

#### Size `[size: Bool]`

This will hold whether or not the shader should have a size argument. If the shader should have a size argument, set this to true. If the shader should not have a size argument, set this to false.

#### Bounding `[bounding: Bool]`

This will hold whether or not the shader should have a bounding argument. If the shader should have a bounding argument, set this to true. If the shader should not have a bounding argument, set this to false.

#### Function `[function: String]`

This will hold the name of the function that will be called when the shader is run. Be mindful of spelling and capitalization, hence why it is recommended to keep the file name and function name similar.

#### Category `[category: Categories]`

This will hold the category of the shader. Whether it is a color shader, a distortion shader, or a layer shader. This will be used to display the category of the shader category button in the detail view.

### Arguments `[arguments: [Argument]]`

This will hold the arguments that will be passed into the shader. Make sure they are in the same order as the arguments in the shader function. See the ShaderShowcases.swift file for examples.