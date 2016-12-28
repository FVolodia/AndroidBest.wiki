**1. For use Dialog Fragment (All display)**

`getDialog().getWindow().requestFeature(Window.FEATURE_NO_TITLE);`

**2. Generate android debug key**

`keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android `

**3. GIT commands**

`git checkout -b feature_#1234` - create new branch from current

`git add .` - add all to git

`git tag v1.2.0` - add tag for branch (Don't forget add tag until push)


**4. Drawable 2 side borders**

` <?xml version="1.0" encoding="utf-8"?>
<layer-list xmlns:android="http://schemas.android.com/apk/res/android">
    <item>
        <shape>
            <padding android:bottom="1dp" android:left="0dp" android:right="1dp"
                android:top="0dp"/>
            <solid android:color="#00CCCCCC"/>
        </shape>
    </item>
    <item>
        <shape>
            <padding android:bottom="1dp" android:left="0dp" android:right="1dp"
                android:top="0dp"/>
            <solid android:color="#30CCCCCC"/>
        </shape>
    </item>
    <item>
        <shape>
            <padding android:bottom="1dp" android:left="0dp" android:right="1dp"
                android:top="0dp"/>
            <solid android:color="#50CCCCCC"/>
        </shape>
    </item>

    <!-- Background -->
    <item>
        <shape>
            <solid android:color="@color/white"/>
            <corners android:radius="1dp"/>
        </shape>
    </item>
</layer-list> `
