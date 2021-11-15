# ViewControllers

## WelcomeViewController

The following steps are managed in this ViewController.

### **Select Server** at beginning

There is a **ServerSelectionViewController** for NavCog3 app, but it will not be displayed for Miraikan app.

The server for Miraikan is selected programmatically.
```
if (config.serverList == nil) { // load server list
    NSLog(@"loading serverlist.json");
    dispatch_async(dispatch_get_main_queue(), ^{
        self.statusLabel.text = NSLocalizedString(@"CheckServerList", @"");
    });
    [[ServerConfig sharedConfig] requestServerList:^(ServerList *list) {
        // The first (and only) server is for Miraikan
        config.selected = list.firstObject;
        [self checkConfig];
        if (list) { retryCount = 0; }
    }];
}
```

### Check for **agreement**

By default for developers, agreement is agreed.

The **AgreementViewController** will not show for both NavCog3 and Miraikan apps.
```
if (config.agreementConfig == nil) {
    NSLog(@"check agreement");
    dispatch_async(dispatch_get_main_queue(), ^{
        self.statusLabel.text = NSLocalizedString(@"CheckAgreement", @"");
    });
    NSString *identifier = [[NavDataStore sharedDataStore] userID];
    [[ServerConfig sharedConfig] checkAgreementForIdentifier:identifier withCompletion:^(NSDictionary* config) {
        [self checkConfig];
        if (config) { retryCount = 0; }
    }];
    return;
}
else {
    BOOL agreed = [config.agreementConfig[@"agreed"] boolValue];
    
    if (agreed == NO) {
        dispatch_async(dispatch_get_main_queue(), ^{
            [self performSegueWithIdentifier:@"show_agreement" sender:self];
        });
        return;
    } else {
        NSLog(@"no check agreement");
    }
}
```

### Server Configuration

```
if (config.selectedServerConfig == nil) {
    NSLog(@"check server config");
    dispatch_async(dispatch_get_main_queue(), ^{
        self.statusLabel.text = NSLocalizedString(@"CheckServerConfig", @"");
    });
    [[ServerConfig sharedConfig] requestServerConfig:^(NSDictionary *config) {
        [self checkConfig];
        if (config) { retryCount = 0; }
    }];
    return;
}
```

### Map Download

This will open the **DownloadViewController** for the first launch.

After downloading the maps, it will move the files to `Document` directory.

```
NSArray *files = [config checkDownloadFiles];
if ([files count] > 0) {
    NSLog(@"check download files");
    dispatch_async(dispatch_get_main_queue(), ^{
        [self performSegueWithIdentifier:@"show_download" sender:self];
    });
} else {
    NSLog(@"file downloaded");
    NSArray *files = config.downloadConfig[@"map_files"];
    NSFileManager *fm = [NSFileManager defaultManager];
    ...
}
```

### Mode Selection

- **Original**: Open **InitViewController** for mode selection.
- **Miraikan**: Managed by `SettingView` and `MiraikanController` under Miraikan app.

### Open the Miraikan's Home

Finally, put the TabController of Miraikan to the top of window.

The default selected tab is `Home`.

```
TabController *vc = [[TabController alloc] init];
UIWindow *window = UIApplication.sharedApplication.windows.firstObject;
window.rootViewController = vc;
```

## ViewController

It directly uses the interface of HLPWebView.

All the operations for navigation are managed by JavaScript, which is currently not accessible.

## BlindViewController

### checkMapCenter

- Get the current location or the center point on the map
- Determine if it's preview mode

```
[NSTimer scheduledTimerWithTimeInterval:1 target:self selector:@selector(checkMapCenter:) userInfo:nil repeats:YES];
...
- (void) checkMapCenter:(NSTimer*)timer
{
    [_webView getCenterWithCompletion:^(HLPLocation *loc) {
        if (loc != nil) {
            [NavDataStore sharedDataStore].mapCenter = loc;
            HLPLocation *cloc = [NavDataStore sharedDataStore].currentLocation;
            if (isnan(cloc.lat) || isnan(cloc.lng)) {
                NSDictionary *param =
                @{
                  @"floor": @(loc.floor),
                  @"lat": @(loc.lat),
                  @"lng": @(loc.lng),
                  @"sync": @(YES)
                  };
                [[NSNotificationCenter defaultCenter] postNotificationName:MANUAL_LOCATION_CHANGED_NOTIFICATION object:self userInfo:param];
                // Without iBeacon environment, the current location is the map's center point
                isPreview = YES;
            }
            [self updateView];
            [timer invalidate];
        }
    }];
}
```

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
...
- (void) destinationChanged: (NSNotification*) note
{
    [_webView initTarget:[note userInfo][@"destinations"]];
    
    NavDataStore *nds = [NavDataStore sharedDataStore];
    NavDestination *from = [NavDataStore destinationForCurrentLocation];
    NavDestination *to = [nds destinationByID: self.destId];
    NSUserDefaults *ud = [NSUserDefaults standardUserDefaults];
    
    __block NSMutableDictionary *prefs = [@{
                            @"dist":@"500",
                            @"preset":@"9",
                            @"min_width":@"8",
                            @"slope":@"9",
                            @"road_condition":@"9",
                            @"deff_LV":@"9",
                            @"stairs":[ud boolForKey:@"route_use_stairs"]?@"9":@"1",
                            @"esc":[ud boolForKey:@"route_use_escalator"]?@"9":@"1",
                            @"elv":[ud boolForKey:@"route_use_elevator"]?@"9":@"1",
                            @"mvw":[ud boolForKey:@"route_use_moving_walkway"]?@"9":@"1",
                            @"tactile_paving":[ud boolForKey:@"route_tactile_paving"]?@"1":@"",
                            } mutableCopy];
    [[AVAudioSession sharedInstance] setCategory:AVAudioSessionCategoryPlayback
                                     withOptions:AVAudioSessionCategoryOptionAllowBluetooth
                                           error:nil];
    [[AVAudioSession sharedInstance] setActive:YES error:nil];
    [nds requestRouteFrom:from.singleId
                       To:to._id withPreferences:prefs complete:^{
        nds.previewMode = isPreview;
        nds.exerciseMode = NO;
    }];
}
```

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

- Same statements as in `- (void)prepareForDealloc`
- Called when back to previous view or opening a tab item
- Prevent TTS from repeating when starting navigation again