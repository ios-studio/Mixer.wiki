To set up an @IBDesignable label using Mixer goes as follows:


```Swift
import Mixer
```

In your label, assign color `rawValue` to an `@IBInspectable` variable. Interface builder does not yet support enums, so the mapping from string to enum is done in `setupLabel`

```Swift
import Mixer

@IBDesignable class MyLabel: UILabel {
    
    let mixer = Mixer(bundle: NSBundle(forClass: MyLabel.self))
    
    @IBInspectable var color: String = MyColor.Blue.rawValue {
        didSet {
            setupLabel()
        }
    }

    override init(frame: CGRect) {
        super.init(frame: frame)
        setupLabel()
    }
    
    required init?(coder aDecoder: NSCoder) {
        super.init(coder: aDecoder)
        setupLabel()
    }
    
    private func setupLabel() {
        self.tintColor = mixer.colorFor(color)
    }

}
```