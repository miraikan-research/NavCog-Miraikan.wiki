## Overview

There are two parts of components for different usage.

- Those in [MiraikanController.swift]: The top level controllers (MiraikanController, BaseNavController, TabController)
- Under components/ folder: The UIViewController and UIView to be inherited or used as placeholder.

[MiraikanController.swift]: https://github.com/miraikan-research/NavCog-Miraikan/blob/main/Miraikan/MiraikanController.swift

**Overview in screenshots**

![Part 1](https://github.com/miraikan-research/Miraikan-Screenshots/blob/main/components/miraikan_components.001.jpeg)

![Part 2](https://github.com/miraikan-research/Miraikan-Screenshots/blob/main/components/miraikan_components.002.jpeg)

## Top level controllers

### MiraikanController:

https://github.com/miraikan-research/NavCog-Miraikan/blob/b119b4267cd9b61969a7e2ffdc2256b28c7c8acb/Miraikan/MiraikanController.swift#L33

**Features**

- The default item of `TabController`.
- The parent UIViewController of `Home` view.
- Request location notification permission.
- Initialize the data for `schedules` and `events`, and create local notifications for those events.
- **Note**: In current process, only the sample notifications for communicator talks will be created.
- Start the HLPLocationManager.

**Lifecycle**

- The root view is replaced by `Home` at the beginning when `wildDidLoad`.
- All those statements inside `viewdDidLoad` would not be executed again when the view is reloaded.

### BaseNavController

https://github.com/miraikan-research/NavCog-Miraikan/blob/b0622997f1dff0bb9c7c1f36d210e0ad17752fbc/Miraikan/MiraikanController.swift#L140

**Basic**

The basic functions of UINavigationController.

**NavCog3 Integration**

Open the `BlindViewController` or `ViewController` in NavCog3 with nodeId and automatically start navigation.

- _BlindViewController_: Implemented
- _ViewController_: Automatic navigation for `ViewController` is to be implemented when the JavaScript source code is clear.

### TabController

https://github.com/miraikan-research/NavCog-Miraikan/blob/b0622997f1dff0bb9c7c1f36d210e0ad17752fbc/Miraikan/MiraikanController.swift#L116

Basic UITabBarController functions

- Default item: MiraikanController

## Components

### Parent UIView and UIViewController

- [BaseController]
- [BaseListController]\: `UITableViewController` to be inherited. There is only one UITableView as the root view.
- [BaseView]\: The base `UIView` including the variables and functions to calculate layout size and call parent controllers.
- [BaseScrollView]\: `UIScrollView` for those irregular layouts with height beyonds the screen height.
- [BaseListView]\: `BaseView` with an `UITableView` for those regular layouts displaying a list of specific data. This can be used as a subview.
- [BaseRow]\: The same as `BaseView`, but inherits `UITableViewCell`.

[BaseController]: https://github.com/miraikan-research/NavCog-Miraikan/blob/main/Miraikan/Components/BaseController.swift
[BaseListController]: https://github.com/miraikan-research/NavCog-Miraikan/blob/main/Miraikan/Components/BaseListController.swift
[BaseView]: https://github.com/miraikan-research/NavCog-Miraikan/blob/main/Miraikan/Components/BaseView.swift
[BaseScrollView]: https://github.com/miraikan-research/NavCog-Miraikan/blob/main/Miraikan/Components/BaseScrollView.swift
[BaseListView]: https://github.com/miraikan-research/NavCog-Miraikan/blob/main/Miraikan/Components/BaseListView.swift
[BaseRow]: https://github.com/miraikan-research/NavCog-Miraikan/blob/main/Miraikan/Components/BaseListController.swift

**Tips**:

- For UITableView with customized `UITableViewCell`, the height for each cell is dynamically calculated with `sizeThatFits` function
- When using HTTP request, `UIScrollView` and `UITableView` must be reloaded when the request is finished.

### Customized

The elements customized for specific usage.

- [ArrowView](https://github.com/miraikan-research/NavCog-Miraikan/blob/b0622997f1dff0bb9c7c1f36d210e0ad17752fbc/Miraikan/Components/Customized.swift#L34)
- [AutoWrapLabel](https://github.com/miraikan-research/NavCog-Miraikan/blob/b0622997f1dff0bb9c7c1f36d210e0ad17752fbc/Miraikan/Components/Customized.swift#L101)
- [UnderlinedLabel](https://github.com/miraikan-research/NavCog-Miraikan/blob/b0622997f1dff0bb9c7c1f36d210e0ad17752fbc/Miraikan/Components/Customized.swift#L117)
- [BaseButton](https://github.com/miraikan-research/NavCog-Miraikan/blob/b0622997f1dff0bb9c7c1f36d210e0ad17752fbc/Miraikan/Components/Customized.swift#L168)
- [NaviButton](https://github.com/miraikan-research/NavCog-Miraikan/blob/b0622997f1dff0bb9c7c1f36d210e0ad17752fbc/Miraikan/Components/Customized.swift#L188)
- [RadioButton](https://github.com/miraikan-research/NavCog-Miraikan/blob/b0622997f1dff0bb9c7c1f36d210e0ad17752fbc/Miraikan/Components/Customized.swift#L217)

