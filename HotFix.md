**1. For use Dialog Fragment (All display)**

`getDialog().getWindow().requestFeature(Window.FEATURE_NO_TITLE);`

**2. Generate android debug key**

`keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android `