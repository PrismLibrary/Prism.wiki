## Prism for WPF (6.1.1-pre1)
* PopupWindowAction - Added default buttons to Notification dialogs
* Fixed #174: PopupWindowAction - Improved CenterOverAssociatedObject logic
* Fixed #175: PopupWindowAction - added StartupWindowLocation property
* Fixed #228: PopupWindowAction - set window owner

## Prism for UWP (6.0.2-pre1)

* Added NavigationStateChanged event to DeviceGestureService.
* Refactored BackStack manipulation on the IFrameFacade interface.

## Prism for Xamarin.Forms (6.2.0-pre1)

* Added support for [Ninject]() container
* Added URI based navigation
* Added deep linking navigation - Example: NavigationService.Navigate("MyMasterDetail/MyNavigationPage/ViewA")
* Removed INavigationPageProvider **(Breaking)**
* Removed NavigationPageProviderAttribute **(Breaking)**
* Deprecated CreateMainPage() method
* Deprecated InitializeShell() method
* Added new OnInitialized method in the Bootstrapper that should be used to call the NavigationService.Navigate method to navigate to the MainPage
