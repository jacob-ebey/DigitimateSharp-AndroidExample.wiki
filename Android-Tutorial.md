Digitimate
==========
Digitimate is an up and coming service for verifying users mobile numbers. This tutorial will show you have to easily integrate mobile number verification in your android application using DigitimateSharp.

Flow
----
Many banking applications use mobile number verification as a form of security. The workflow is normally something like the following:

1. Register number with the service.
2. Send random token to entered number.
3. Verify sent token against entered token.

This is the normal way of doing it, but in this quick example we will be sending the token to the number of the device the application is running on.

Dive In
-------
+ Create a new Android App solution in Xamarin Studio.

+ Add the DigitimateSharp NuGet package to the project.

+ Add Read Phone State and Internet permissions to your android manifest.

+ Make your Main.axml layout look like the following:
```XML
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent">
    <TextView
    	android:id="@+id/status"
    	android:layout_width="match_parent"
    	android:layout_height="wrap_content"
    	android:text="Sending message to mobile number..." />
    <TextView
    	android:layout_width="match_parent"
    	android:layout_height="wrap_content"
    	android:text="Enter the code sent to your mobile number" />
    <EditText
    	android:id="@+id/myInput"
    	android:layout_width="match_parent"
    	android:layout_height="wrap_content"
    	android:inputType="number" />
    <Button
        android:id="@+id/myButton"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Verify Number" />
</LinearLayout>
```

+ Add the following usings to your MainActivity:
```C#
using System.Threading.Tasks;

using Android.Telephony;

using DigitimateSharp;
using Result = DigitimateSharp.Result;
```

+ Next we will send the user a code when they open the application and verify the code is valid when they push the button. In your ```OnCreate``` in your main activity add the following code:
```C#
protected override void OnCreate(Bundle bundle)
{
    base.OnCreate(bundle);

    // Set our view from the "main" layout resource
    SetContentView(Resource.Layout.Main);

    // Get our elements from the layout resource
    TextView status = FindViewById<TextView>(Resource.Id.status);
    EditText input = FindViewById<EditText>(Resource.Id.myInput);
    Button button = FindViewById<Button>(Resource.Id.myButton);

    // Create the digitimate client instance
    Digitimate validator = new Digitimate("yourEmailHere@email.com");

    // Get the users phone number
    TelephonyManager manager = (TelephonyManager)GetSystemService(TelephonyService);
    if (manager == null || string.IsNullOrWhiteSpace(manager.Line1Number))
    {
        button.Enabled = false;
        status.Text = "No phone number avaliable. Can not send code.";
        return;
    }
    string phoneNumber = manager.Line1Number;

    // Send a code to the phone number
    Task<Result> sendTask = validator.SendCodeAsync(phoneNumber);

    // Once the send has finished check to see if it was successful
    sendTask.ContinueWith((t) =>
        {
            // If the send was good, show that, else show the error from the server
            if (t.Result.OperationSuccessful)
                status.Text = "Message sent to mobile number...";
            else
                status.Text = t.Result.ErrorMessage;
        });

    // When the button is clicked
    button.Click += async (sender, e) =>
    {
        // Get the token entered by the user
        string token = input.Text;

        // Check the code they entered
        CheckCodeResult result = await validator.CheckCodeAsync(phoneNumber, token);

        // If the check was good, show that or show the server error
        if (result.ValidCode)
            status.Text = "Phone number verified...";
        else
            status.Text = result.ErrorMessage;
    };
}
```

+ Now enjoy the benefits of an easy to use mobile number verification library and go make something cool!