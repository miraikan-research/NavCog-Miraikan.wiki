# ViewControllers

## WelcomeViewController

The following steps are managed in this ViewController.

### **Select Server** at beginning

There is a **ServerSelectionViewController** for NavCog3 app, but it will not be displayed for Miraikan app.

The server for Miraikan is selected programmatically.

https://github.com/miraikan-research/NavCog-Miraikan/blob/b119b4267cd9b61969a7e2ffdc2256b28c7c8acb/NavCog3/WelcomViewController.m#L107-L117

### Check for **agreement**

By default for developers, agreement is agreed.

The **AgreementViewController** will not show for both NavCog3 and Miraikan apps.

https://github.com/miraikan-research/NavCog-Miraikan/blob/b119b4267cd9b61969a7e2ffdc2256b28c7c8acb/NavCog3/WelcomViewController.m#L125-L136

### Server Configuration

https://github.com/miraikan-research/NavCog-Miraikan/blob/b119b4267cd9b61969a7e2ffdc2256b28c7c8acb/NavCog3/WelcomViewController.m#L150-L159

### Mode Selection

- **Original**: Open **InitViewController** for mode selection.
- **Miraikan**: Managed by `SettingView` and `MiraikanController` under Miraikan app.

### Open Miraikan's Home page

Finally, put the TabController of Miraikan to the top of window.

The default selected tab is `Home`.

https://github.com/miraikan-research/NavCog-Miraikan/blob/b119b4267cd9b61969a7e2ffdc2256b28c7c8acb/NavCog3/WelcomViewController.m#L212-L215

## ViewController

It directly uses the interface of HLPWebView.

All the operations for navigation are managed by JavaScript, which is currently not accessible.

## BlindViewController

### checkMapCenter

- Get the current location or the center point on the map
- Determine if it's preview mode

```
[NSTimer scheduledTimerWithTimeInterval:1 target:self selector:@selector(checkMapCenter:) userInfo:nil repeats:YES];
```
https://github.com/miraikan-research/NavCog-Miraikan/blob/b119b4267cd9b61969a7e2ffdc2256b28c7c8acb/NavCog3/BlindViewController.m#L230-L253

### locationChanged

- Start navigation when location is changed the first time
- It is not clean enough, but tested working to prevent navigation to be started multiple time with this condition:
`[[DialogManager sharedManager] isAvailable] && !isActive`

```
[[NSNotificationCenter defaultCenter] addObserver:self selector:@selector(locationChanged:) name:NAV_LOCATION_CHANGED_NOTIFICATION object:nil];
...
- (void) locationChanged: (NSNotification*) note
{
    dispatch_async(dispatch_get_main_queue(), ^{
        ...
        [self dialogHelperUpdate];
    });
}
...
- (void) dialogHelperUpdate
{
    if ([[DialogManager sharedManager] isAvailable] && !isActive) {
        ...
        if (!isNaviStarted && [[NavDataStore sharedDataStore] reloadDestinations:NO]) {
            [NavUtil showModalWaitingWithMessage:NSLocalizedString(@"Loading, please wait",@"")];
        }
    }
    ...
}
```

### didNavigationStarted

```
- (void)didNavigationStarted:(NSDictionary *)properties
{
   isNaviStarted = YES;
   ...
}
```

### destinationChanged

This is the function that shows the route and starts navigation.

```
[[NSNotificationCenter defaultCenter] addObserver:self selector:@selector(destinationChanged:) name:DESTINATIONS_CHANGED_NOTIFICATION object:nil];
```
https://github.com/miraikan-research/NavCog-Miraikan/blob/b119b4267cd9b61969a7e2ffdc2256b28c7c8acb/NavCog3/BlindViewController.m#L755-L786

# NavDataStore

- `[NavDataStore sharedDataStore]`: The singleton manages current location, destination and route
- `NavDestination *from = [NavDataStore destinationForCurrentLocation];`
- `NavDestination *to = [nds destinationByID: self.destId];`
- `from.singleId`: The first nodeId when landmark available, or `lat`, `lng` and `floor` of current location
- `to._id`: The nodeId of destination

# Modification of Lifecycle

### original

`- (void)prepareForDealloc`: 

This would be called when opening **InitViewController** from **SettingViewController** for mode selection.

_BlindViewController_

`[[NSNotificationCenter defaultCenter] addObserver:self selector:@selector(prepareForDealloc) name:REQUEST_UNLOAD_VIEW object:nil];`

_SettingViewController_

```
if ([setting.name isEqualToString:@"back_to_mode_selection"]) {
    [[NSNotificationCenter defaultCenter] postNotificationName:REQUEST_UNLOAD_VIEW object:self];
    [self dismissViewControllerAnimated:YES completion:nil];
}
```

### Miraikan

`- (void)viewWillDisappear:(BOOL)animated`: 

Since the SettingViewController for NavCog3 would not be opened in Miraikan app, all those statements in `- (void)prepareForDealloc` are moved into this function.

- Called when back to previous view or opening a tab item
- Prevent TTS from repeating when starting navigation again