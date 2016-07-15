## Prism for Xamarin.Forms (6.2.0-pre7)

* Fixed #476: Deep linked navigation isn't working on Windows 8.1 and UWP
* Fixed #541: Master Detail page icons not working properly
* Fixed #637: UWP: Navigating with Absolute Uri and back button remaining
* Fixed #649: DisplayActionSheet broken on iOS
* Fixed #570: Added IMasterDetailPageOptions to allow the control over whether the Master is presented after navigation
* Fixed #576: Add logging for failed navigation
* Fixed #616: OnNavigatedFrom not called when using absolute URI
* Fixed #618:  Unable to register multiple platform specific types or platform specific singletons
* Fixed #666: Improve `RegisterTypeForNavigation<TVIew, TVIewModel>()`
* Fixed #673: Removed `NavigateAsync<TViewModel>` **(Breaking)**
* Fixed #675: Improve MasterDetailPage with NavigationPage scenarios with INavigationPageOptions

* Changed `RegisterTypeForNavigation<TView, TVIewModel>()` **(Breaking)**.  It now uses the TViewModel provided as the BindingContext via the ViewModelocator, and no longer uses the TVIewModel.Full name as the navigation key. It follows the standard registration key conventions.

