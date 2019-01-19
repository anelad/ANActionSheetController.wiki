# Creating ANActionSheetController

ANActionSheetController works same as UIAlertController. Just initialize it and present.

**Be careful! ANActionSheetController needs at least 1 action!**

```swift
let actionSheet = ANActionSheetController.init(title: nil , message: nil)

... add actions, customize etc ...

myController.present(actionSheet, animated: true, completion: nil)
```

# Title and Message

ANActionSheetController might have a title and/or a message, or neither of them.

```swift
// Without title and message
let actionSheet = ANActionSheetController.init(title: nil , message: nil)
// With only title
let actionSheet = ANActionSheetController.init(title: "aTitle" , message: nil)
// With only message
let actionSheet = ANActionSheetController.init(title: nil , message: "aMessage")
// With title and message both
let actionSheet = ANActionSheetController.init(title: "aTitle" , message: "aMessage")
```

# Customization

ANActionSheetController is highly customizable. You can customize it with using constroller's `appearence` attribute which is kind of `ANActionSheetAppearence` struct:

```
myActionSheet.appearence.seperatorSize = 6
myActionSheet.appearence.shadowRadius = 30
// and more
```

When your app will have many action sheets, customizing them one by one is not a good idea. To solve this problem; I recommend you to implement it as a static computed `ANActionSheetAppearence` variable in an extension of `ANActionSheetAppearence`.

```swift

extension ANActionSheetAppearence {

  static var aCustomAppearence: ANActionSheetAppearence = {
    var customAppearence = ANActionSheetAppearence.init()

    customAppearence.actionAppearence.titleColor = UIColor(red:0.929, green:0.922, blue:0.923, alpha: 1.000)
    customAppearence.actionAppearence.color = UIColor(red:0.69, green:0.714, blue:0.616, alpha: 1.000)
    customAppearence.buttonSeperatorColor = UIColor.init(red: 0.427, green: 0.498, blue: 0.192, alpha: 1)

    customAppearence.cancelActionAppearence.color = UIColor(red:0.929, green:0.922, blue:0.923, alpha: 1.000)
    customAppearence.cancelActionAppearence.titleColor = UIColor.init(red: 0.427, green: 0.498, blue: 0.192, alpha: 1)

    customAppearence.titleViewAppearence.backgroundColor = UIColor(red:0.929, green:0.922, blue:0.923, alpha: 1.000)
    customAppearence.titleViewAppearence.messageTextColor = UIColor(red:0.415, green:0.545, blue:0, alpha: 1.000)
    customAppearence.titleViewAppearence.titleTextColor = UIColor.init(red: 0.427, green: 0.498, blue: 0.192, alpha: 1)
    customAppearence.titleViewAppearence.titleFont = UIFont.init(name: "IntroRustG-Base2Line", size: 17)!

    customAppearence.shadowColor = UIColor.darkGray.cgColor
    customAppearence.shadowOffset = CGSize.zero
    customAppearence.shadowOpacity = 0.7
    customAppearence.shadowRadius = 10
    customAppearence.seperatorSize = 6

    return customAppearence
  }()
}


// and use it whenever you present an action sheet
myActionSheet.appearence = ANActionSheetAppearence.aCustomAppearence
myController.present(myActionSheet, animated: true, completion: nil)
```

**NOTE**: You should do customizations before you present the action sheet!

# Actions

`ANActionSheetAction` is a protocol, inherited by 2 structs, `ANActionSheetNormalAction` and `ANActionSheetCustomAction`.

Generally, you just going to use the `ANActionSheetNormalAction`. Their attributes will be defined by the action sheet controller's itself. Which means all of them will look the same.

But if you want to create a custom action, different looking one than others, you should use the `ANActionSheetCustomAction`.

For example; you have 3 actions, *save*, *edit*, *delete*. But you want to set *delete* action's title to red color, and others' to blue.

Now, you should use `ANActionSheetCustomAction` for *delete* action and customize its attributes.

```swift
...

// normal actions
let saveAction = ANActionSheetNormalAction.init(title: "Save", handler: {... do stuff ...})
let editAction = ANActionSheetNormalAction.init(title: "Edit", handler: {... do stuff ...})

// custom action
var deleteActionAppearence = ANActionSheetAppearence.CustomActionAppearence.init()
deleteActionAppearence.titleColor = .red

let deleteAction = ANActionSheetCustomAction.init(title: "Delete", apperarence: deleteActionAppearence, handler: {... do stuff ...})

// add actions
myActionSheet.addAction(saveAction)
myActionSheet.addAction(editAction)
myActionSheet.addAction(deleteAction)

...
```

# Cancel Action

You might need a cancel button on your action sheet. Its requirement is optional.

```swfit
myActionSheet.setCancelAction(title: "Cancel Button")
```

# Extra Information

- On iPad, the action sheet width will be 1/2 of the screen width. On iPhone, the action sheet width will be 9/10 of the screen width on portrait and 7/10 on landscape.

- If the height of the action sheet is greater than the screen -generally occurs on landscape oriented iPhone screen- UIScrollView will be activated. I do not think that this is the best approach, but I have no other ideas yet. Please contribute if you have better options.

- Due to view hierarchy; background and separator colors yo set may not look like as expected when you use transparent backgrounds and/or separators.