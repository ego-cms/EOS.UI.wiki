Interface that should be implemented by object which will be responsible for control-theme communication.
## Methods
Type | Method | Description
------------ | ------------ | -------------
**[IEOSTheme](../wiki/IEOSTheme)** | **GetCurrentTheme()** | gets current theme
**void** | **SetCurrentTheme(EOSThemeEnumeration themeEnumeration)** | set current theme
**T** | **GetEOSProperty\<T\>(IEOSThemeControl control, string propertyName)** | gets property for control from current theme. If control has EOS style, style's property will be returned
**T** | **GetEOSProperty\<T\>(string propertyName)** | gets property from current theme by name.