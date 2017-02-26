##Prism (6.3)
* Fixed #755: PubSubEvent without a payload - Virtual method-signature is missing
* Fixed #785: Remove DelegateCommand.FromAsyncHandler **Phase 1- marked as obsolete (Will be Breaking)**

##Prism for Xamarin.Forms (6.3)
* Fixed #744: INavigationAware not called on hardware/software back buttons
* Fixed #754: NavigationService Extensibility
* Fixed #759: DryIoC package references incorrect NuGet package
* Fixed #776: Add support for OnNavigatingTo to INavigationAware **Breaking**
* Fixed #787: Update Xamarin Studio Template Pack to use IPlatformInitializer 
* Fixed #788: TabbedPage - add support for IActiveAware
* Fixed #789: Error loading project template pack - Xamarin Studio
* Fixed #793: Find a way to clean up Views/VMs when popping off the nav Stack with new IDestructible interface
* Fixed #808: Added IDevice to abstract Xamarin.Forms.Device static methods

###Navigation updates
* IConfirmNavigationAware and IConfirmNavigationAwareAync no longer implements INavigationAware **Breaking**

##Prism for WPF (6.3)
No updates

##Prism for Windows (6.3)
* Removed strong naming
* #281: Added a hook to provide restoring the application state
* #795: Fix resuming from suspension (without termination)