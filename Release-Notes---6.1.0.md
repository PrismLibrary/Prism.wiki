**Breaking Change** - Signed all Prism assemblies with strong name. With the exception of Prism.Forms.dll, and Prism.Unity.Forms.dll, because Xamarin assemblies are not signed.

- View the [ReadMe](https://github.com/PrismLibrary/Prism/blob/master/README.md) for the new NuGet packages for UWP and Xamarin.Forms

## Prism for WPF (6.1)

[See all issues completed in this release](https://github.com/PrismLibrary/Prism/issues?q=milestone%3A%22%5BWPF%5D+Prism+6.1.0%22+is%3Aclosed)

* Upgraded to Unity 4.0.1
* Reverted NavigationParameters back to `IEnumerable<KeyValuePair<string, object>>` (**Breaking from 6.0**)
* Fixed issue #155: Bootstrapper.CreateShell is now virtual (no longer abstract)
* Fixed issue #169: WindowStyle on PopupWindowAction for third party window is not working as expected.
* Fixed Issue #170: Please provide one more extension method for UnityContainer to register type for navigation without a key (fixed for Unity, Autofac, and StructureMap)
* Fixed Issue # 176: Experience error after upgrading to Unity 4


## Prism for UWP (6.0)

[See all completed issues in this release](https://github.com/PrismLibrary/Prism/issues?q=milestone%3A%22%5BUWP%5D+6.0+RTM+Release%22+is%3Aclosed)

* Initial Release of Prism for Universal Windows Platform

## Prism for Xamarin.Forms (6.0)

[See all completed issues in this release](https://github.com/PrismLibrary/Prism/issues?q=milestone%3A%22%5BXF%5D+6.0+RTM+Release%22+is%3Aclosed)

RTM Nuget Packages have now been created for Prism for Xamarin.Forms.  Unity has been separated out of the Prism.Forms preview packages and can now be found in the [Prism.Unity](https://www.nuget.org/packages/Prism.Unity/) package.  To upgrade your current Prism.Forms preview apps, simply install the [Prism.Unity](https://www.nuget.org/packages/Prism.Unity/) NuGet package.

* Released Prism.Forms v6.0 as RTM
* Added dialog service
* Added NavigationPageProviderAtrribute to allow navigating to pages other than ContentPage
* Upgraded to Xamarin.Forms 1.5.0.6447
* Upgraded to Unity 4.0.1
* Removed NavigationService from Bootstrapper (**breaking**)
* Fixed DelegateCommand.CanExecuteChanged being collected
* Fixed bug with the useModalNavigation parameter always being true
* Removed INavigationServieAware interface (**breaking**)
