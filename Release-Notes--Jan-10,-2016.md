## Prism for WPF (6.1.1-pre2)
* PopupWindowAction - Added default buttons to Notification dialogs
* Fixed #174: PopupWindowAction - Improved CenterOverAssociatedObject logic
* Fixed #175: PopupWindowAction - added StartupWindowLocation property
* Fixed #228: PopupWindowAction - set window owner
* Fixed #371: Ability to clear all views from a region
* Fixed #385: TriggerParameterPath in InvokeCommandAction
* Fixed #382: Exception thrown when removing views from AllActiveRegion when view/viewModel has KeepAlive = false

## Prism for UWP (6.0.2-pre1)

* Added NavigationStateChanged event to DeviceGestureService.
* Refactored BackStack manipulation on the IFrameFacade interface.

## Prism for Xamarin.Forms (6.2.0-pre4)

* Added support for [Ninject]() container
* Added URI based navigation
* Added deep linking navigation - Example: NavigationService.Navigate("MyMasterDetail/MyNavigationPage/ViewA")
* Removed INavigationPageProvider **(Breaking)**
* Removed NavigationPageProviderAttribute **(Breaking)**
* Deprecated CreateMainPage() method
* Deprecated InitializeShell() method
* Added new OnInitialized method in the Bootstrapper that should be used to call the NavigationService.Navigate method to navigate to the MainPage
* Fixed #388: MasterDetail navigation doesn't close drawer when navigating to the same page
* Fixed #408: Modal navigation while wrapping target pages in NavigationPage does not animate
* Deprecated Bootstrapper
* Added PrismApplicationBase
* INavigationService methods now returns a Task for async/await scenarios
* Added IConfirmNavigationAsync interface for async/await scenarios
* Improved INavigationService.GoBack logic.
* Added absolute URI functionality - replace entire application nav stack when using absolute URI
* Added Modularity
* Fixed #451: launch modal from master page
* Fixed #492: MasterDetail OnNavigatedFrom with NavigationPage
* Fixed #460: Issue with OnNavigatedTo in Modal push
* Fixed #516: PrismApplication constructor protected and virtual member call

Prism.Unity.Forms
* Deprecated UnityBootstrapper
* Added PrismApplication

Prism.Ninject.Forms
* Deprecated NinjectBootstrapper
* Added PrismApplication
