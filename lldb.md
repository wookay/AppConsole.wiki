```swift
(lldb) expr self.label.text = "hello"
(lldb) expr self.label.backgroundColor = UIColor.redColor()
(lldb) expr self.label.frame
(CGRect) $R3 = (origin = (x = 10, y = 50), size = (width = 300, height = 200))
(lldb) expr self.label.frame = CGRectMake(0,0,100,100)
(lldb) expr self.label.alpha
(CGFloat) $R5 = 1
(lldb) expr self.label.alpha = 0.5
```