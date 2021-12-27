## Summary

For details, please check about the source code comment for each component.

## Controllers

### BaseController

https://github.com/miraikan-research/NavCog-Miraikan/blob/93fda265d1a4feaa1217191e47529824149086c9/Miraikan/Components/BaseController.swift#L30-L37

### BaseListController

To be replaced by BaseContoller with BaseListView for clearer structure and easier management.

https://github.com/miraikan-research/NavCog-Miraikan/blob/93fda265d1a4feaa1217191e47529824149086c9/Miraikan/Components/BaseListController.swift#L108-L111

### MiraikanController

https://github.com/miraikan-research/NavCog-Miraikan/blob/93fda265d1a4feaa1217191e47529824149086c9/Miraikan/MiraikanController.swift#L31-L34

### TabController

https://github.com/miraikan-research/NavCog-Miraikan/blob/93fda265d1a4feaa1217191e47529824149086c9/Miraikan/MiraikanController.swift#L115-L118

### BaseNavController

https://github.com/miraikan-research/NavCog-Miraikan/blob/93fda265d1a4feaa1217191e47529824149086c9/Miraikan/MiraikanController.swift#L150-L153

## Views

### BaseView

https://github.com/miraikan-research/NavCog-Miraikan/blob/93fda265d1a4feaa1217191e47529824149086c9/Miraikan/Components/BaseView.swift#L31-L38

To be combined with BaseController for better lifecycle management.

e.g.

```
protocol BaseDelegate {
    func didLoad()
    fucc willAppear()
}

...

func viewDidLoad() {
    baseDelegate?.didLoad()
}

func viewWillAppear() {
    baseDelegate?.willAppear()
}
```

### BaseListView

A BaseView that implemented with `UITableView`.

https://github.com/miraikan-research/NavCog-Miraikan/blob/93fda265d1a4feaa1217191e47529824149086c9/Miraikan/Components/BaseListView.swift#L31-L35

### BaseWebView

A BaseView that implemented with `WKWebView`.

https://github.com/miraikan-research/NavCog-Miraikan/blob/93fda265d1a4feaa1217191e47529824149086c9/Miraikan/Components/BaseWebView.swift#L35-L38

### BlankView

A BaseView that showing "View not available' message.

https://github.com/miraikan-research/NavCog-Miraikan/blob/93fda265d1a4feaa1217191e47529824149086c9/Miraikan/Components/BlankView.swift#L31-L34

### BaseScrollView

Currently, it is only used for EventView, where the layout is irregular.

It might be easier using HTML template instead.

https://github.com/miraikan-research/NavCog-Miraikan/blob/93fda265d1a4feaa1217191e47529824149086c9/Miraikan/Components/BaseScrollView.swift#L30-L33

## Customized

The elements customized for specific designation.

https://github.com/miraikan-research/NavCog-Miraikan/blob/main/Miraikan/Components/Customized.swift

- [AutoWrapLabel](https://github.com/miraikan-research/NavCog-Miraikan/blob/93fda265d1a4feaa1217191e47529824149086c9/Miraikan/Components/Customized.swift#L30-L34)
- [UnderlinedLabel](https://github.com/miraikan-research/NavCog-Miraikan/blob/93fda265d1a4feaa1217191e47529824149086c9/Miraikan/Components/Customized.swift#L47-L50)
- [BaseButton](https://github.com/miraikan-research/NavCog-Miraikan/blob/93fda265d1a4feaa1217191e47529824149086c9/Miraikan/Components/Customized.swift#L98-L101)
- [ChevronButton](https://github.com/miraikan-research/NavCog-Miraikan/blob/93fda265d1a4feaa1217191e47529824149086c9/Miraikan/Components/Customized.swift#L132-L135)
- [BaseBarButton](https://github.com/miraikan-research/NavCog-Miraikan/blob/93fda265d1a4feaa1217191e47529824149086c9/Miraikan/Components/Customized.swift#L176-L179)
- [StyledButton](https://github.com/miraikan-research/NavCog-Miraikan/blob/93fda265d1a4feaa1217191e47529824149086c9/Miraikan/Components/Customized.swift#L207-L210)
- [RadioButton](https://github.com/miraikan-research/NavCog-Miraikan/blob/93fda265d1a4feaa1217191e47529824149086c9/Miraikan/Components/Customized.swift#L263-L266)
- [BaseSwitch](https://github.com/miraikan-research/NavCog-Miraikan/blob/93fda265d1a4feaa1217191e47529824149086c9/Miraikan/Components/Customized.swift#L315)
- [LinkRow](https://github.com/miraikan-research/NavCog-Miraikan/blob/93fda265d1a4feaa1217191e47529824149086c9/Miraikan/Components/Customized.swift#L332-L335)


## Utils

### Model

The enums used in different classes.

https://github.com/miraikan-research/NavCog-Miraikan/blob/main/Miraikan/Utils/Model.swift

### MiraikanUtil

The static variables and functions.

https://github.com/miraikan-research/NavCog-Miraikan/blob/93fda265d1a4feaa1217191e47529824149086c9/Miraikan/Utils/MiraikanUtil.swift#L30

### ExhibitionDataStore

A singleton that store the exhition data and transfer between different views.

https://github.com/miraikan-research/NavCog-Miraikan/blob/93fda265d1a4feaa1217191e47529824149086c9/Miraikan/Utils/ExhibitionDataStore.swift#L83-L86

### HTTPAdaptor

An adaptor for HTTP requests.

https://github.com/miraikan-research/NavCog-Miraikan/blob/93fda265d1a4feaa1217191e47529824149086c9/Miraikan/Utils/HTTPAdaptor.swift#L37-L40

### ImageAdaptor

An adaptor for editing UIImage.

https://github.com/miraikan-research/NavCog-Miraikan/blob/93fda265d1a4feaa1217191e47529824149086c9/Miraikan/Utils/ImageAdaptor.swift#L30-L33

### DefaultTTS

The TTS class implemented specifically for AI Dialog.

https://github.com/miraikan-research/NavCog-Miraikan/blob/93fda265d1a4feaa1217191e47529824149086c9/Miraikan/Utils/DefaultTTS.swift#L24
