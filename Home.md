## Resources

### Controlling the back stack

Remove MainActivity from the back stack to avoid "Logging in" to previously entered passcodes.

In AndroidManifest.xml, add `android:noHistory="true"` for the MainActivity

However this makes the PasscodeActivity starting to stack up on itself. Fixed by adding ` android:launchMode="singleTop"` to the AndroidManifest.xml


