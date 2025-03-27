This provider inherits from the `PaymentProviderBase<WindcaveSettings>` (from Umbraco.Commerce) and therefore has several overridable properties and methods that have to be coded up as you need.

You need to create this very early, even if it has no working code, in order to register it in the Commerce module of your site. 
Decorate the class with the attribute `[PaymentProvider("windcave", "Windcave", "Windcave payment provider for payments")]` so that it has a visible name and description.

Wcv has its own settings that are defined in the class `WindcaveSettings`
Decorate the three required properties with `[PaymentProviderSetting()]` attribute.

Set that up as bare minimum, save and build and then run. 
You should be able to now go into the U BO/Settings - Commerce and create a Payment Method using this PP.

Optionally in the BO, you can tie in this PP with defaults for Regions or for new Orders.