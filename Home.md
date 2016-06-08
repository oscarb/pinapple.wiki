## Resources

### Controlling the back stack

Remove MainActivity from the back stack to avoid "Logging in" to previously entered passcodes.

In AndroidManifest.xml, add `android:noHistory="true"` for the MainActivity

However this makes the PasscodeActivity starting to stack up on itself. Fixed by adding ` android:launchMode="singleTop"` to the AndroidManifest.xml

### Uncategorized

* Add Multi-Density Images with SVGs | Android Studio ([developer.android.com](https://developer.android.com/studio/write/vector-asset-studio.html))
* Android SVG to VectorDrawable ([inloop.github.io](http://inloop.github.io/svg2android/))
* Tips and Tricks to Design with Pixel Perfection in Adobe Illustrator - Designmodo ([designmodo.com](http://designmodo.com/pixel-perfect-illustrator/))
* android - Different size of strings in the same TextView - Stack Overflow ([stackoverflow.com](http://stackoverflow.com/questions/16335178/different-size-of-strings-in-the-same-textview))
* futurice/android-best-practices: Do's and Don'ts for Android development, by Futurice developers ([github.com](https://github.com/futurice/android-best-practices))
* Android: Styling TextInputLayout - Specktre Blog ([blog.specktre.com](http://blog.specktre.com/blog/2015/11/23/android-styling-textinputlayout/))
