Do you use an app that wouldn't cause any privacy concerns on the cover screen? Notify the developers.

Any app that wants to run on the cover screen can add the following tag to the AndroidManifest to enable cover screen support for a designated activity

    <meta-data android:name="com.samsung.android.activity.showWhenLocked" android:value="true"/>


They will also need to implement some minor detection of the current display. This is done to remain exclusively compatible with the cover widget and avoid displaying their activity above the standard lock screen.

    mDisplayListener = object : DisplayListener {
        override fun onDisplayAdded(display: Int) {}
        override fun onDisplayChanged(display: Int) {
            if (display == 0)
                // Disable display above the lock screen
            else
                // Enable display above the lock screen
                // Technically irrelevant for this scenario
            }
        }
        override fun onDisplayRemoved(display: Int) {}
    }

    val manager = context.getSystemService(Context.DISPLAY_SERVICE) as DisplayManager
    manager.registerDisplayListener(mDisplayListener, Handler(Looper.getMainLooper()))


Display over the lock screen does not require "android.permission.DISABLE_KEYGUARD" because the lock screen remains enabled.

    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O_MR1) {
        setShowWhenLocked(true)
        setTurnScreenOn(true)
        val keyguardManager = getSystemService(Context.KEYGUARD_SERVICE) as KeyguardManager
        keyguardManager.requestDismissKeyguard(this, null)
    } else {
        this.window.addFlags(WindowManager.LayoutParams.FLAG_DISMISS_KEYGUARD or
                WindowManager.LayoutParams.FLAG_SHOW_WHEN_LOCKED or
                WindowManager.LayoutParams.FLAG_TURN_SCREEN_ON)
    }

https://stackoverflow.com/questions/48277302/android-o-flag-show-when-locked-is-deprecated

The actual code required to secure the phone would be the inverse of what is posted above, as the desired result is "normal" functionality.

https://forum.xda-developers.com/t/cover-screen-support-campaign.4330509/