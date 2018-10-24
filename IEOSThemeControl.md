Interface which implemented by controls/components that support [EOS themes](../wiki/IEOSTheme)

## Fields
Type | Field | Description 
------------ | ------------ | -------------
**[IEOSThemeProvider](../wiki/IEOSThemeProvider)** | **GetThemeProvider()** | Gets [EOSThemeProvider](../wiki/IEOSThemeProvider) for control
**void** | **UpdateAppearance()** | Method which redraws control by reseting it's customisation values from theme
**bool** | **IsEOSCustomizationIgnored** | State which shows if all of customisation properties are set from current theme. Blocks UpdateAppearance call, if user set any field manually
**void** | **ResetCustomization()** | Reset all customization fields to theme values, reset IsEOSCustomizationIgnored to false
**[IEOSStyle](../wiki/IEOSStyle)** | **GetCurrentEOSStyle()** | Gets current [EOSStyle](../wiki/IEOSStyle) for control
**void** | **SetEOSStyle(EOSStyleEnumeration style)** | Set predefined [EOSStyle](../wiki/IEOSStyle) for control