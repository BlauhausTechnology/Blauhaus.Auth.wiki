In the .NET Standard class library, register the Ioc dependencies:

```c#
services.RegisterAzureAuthenticationClient<AzureAuthConfig>()
```

The AzureAuthConfig file must inherit from AzureActiveDirectoryClientConfig.
TODO: document where the values come from

### On Android

Add the following to MainActivity:

```c#
protected override void OnActivityResult(int requestCode, Result resultCode, Intent data)
{
    base.OnActivityResult(requestCode, resultCode, data);
    AuthenticationContinuationHelper.SetAuthenticationContinuationEventArgs(requestCode, resultCode, data);
}
``` 

Add the following into AndroidManifest.xml:

```xml
<activity android:name="microsoft.identity.client.BrowserTabActivity">
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
	<category android:name="android.intent.category.DEFAULT" />
	<category android:name="android.intent.category.BROWSABLE" />
	<data android:scheme="msal{client_id}" android:host="auth" />
    </intent-filter>
</activity>
```

