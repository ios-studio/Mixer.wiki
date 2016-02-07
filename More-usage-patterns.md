In order to avoid shotgun surgery in the event you may want to change usage of mixer, write an adapter:

```Swift
class ColorAdapter {
   private let mixer = Mixer(bundle: NSBundle(forClass: ColorService.self))
   
   func colorFor(color: String) -> UIColor? {
       return mixer.colorFor(color)
   }
}
```

If you're a fan of extensions, here's how to extend `UIColor`:

```Swift
extension UIColor {
    init(withName name: String) {
        guard let colorWithName = ColorAdapter().colorFor(name) else { return nil }
        self.init(CIColor: colorWithName.CIColor)
    }
}
```