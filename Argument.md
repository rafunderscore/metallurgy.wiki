```swift
class Argument: Identifiable, ObservableObject {
    var id = UUID()
    let name: String
    @Published var value: Float
    let range: ClosedRange<Float>
    let editable: Bool
}
```

#### Name `[name: String]`

This will hold the name of the argument. This will be used to display the name of the argument in the detail view.

#### Value `[value: Float]`

This will hold the value of the argument. This will be used to display the value of the argument in the detail view.

#### Range `[range: ClosedRange<Float>]`

This will hold the range of the argument. This will be used to display the range of the argument in the detail view.

#### Editable `[editable: Bool]`

This will hold whether or not the argument should be editable. If the argument should be editable, set this to true. If the argument should not be editable, set this to false.