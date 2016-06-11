## Resources

### Material Design Colors

* Material Design Color Palette Generator - Material Palette ([www.materialpalette.com](http://www.materialpalette.com/))

### Material Design Icon

* Icons - Style - Google design guidelines ([material.google.com](https://material.google.com/style/icons.html))
* Supporting Different Densities | Android Developers ([developer.android.com](https://developer.android.com/training/multiscreen/screendensities.html))
* Icon Design Guidelines | Android Developers ([developer.android.com](https://developer.android.com/guide/practices/ui_guidelines/icon_design.html))
* Launcher Icons | Android Developers ([developer.android.com](https://developer.android.com/guide/practices/ui_guidelines/icon_design_launcher.html))
* Material Design Icon Tutorial - YouTube ([www.youtube.com](https://www.youtube.com/watch?v=ZoRE9bv1mcc))
* What Google missed in their guidelines for Material Design iconography — Design, Code and Prototyping ([stories.uplabs.com](https://stories.uplabs.com/what-google-missed-in-their-guidelines-for-material-design-iconography-daf9f88000ec#.lclplcb2t))

#### Sizes

Density | Icon size (px)
--------|----------
ldp     | 36 x 36
mdpi    | 48 x 48
hdpi    | 72 x 72
xhdpi   | 96 x 96
xxhdpi  | 144 x 144
xxxhdpi | 192 x 192

Google Play: 512 x 512 px 

### Cards

* Creating Lists and Cards | Android Developers ([developer.android.com](https://developer.android.com/training/material/lists-cards.html))

### Vector graphics

* Android SVG to VectorDrawable ([inloop.github.io](http://inloop.github.io/svg2android/))
* Add Multi-Density Vector Graphics | Android Studio ([developer.android.com](https://developer.android.com/studio/write/vector-asset-studio.html))
* Working with Drawables | Android Developers ([developer.android.com](https://developer.android.com/training/material/drawables.html#VectorDrawables))

### RecyclerView

* Using the RecyclerView | CodePath Android Cliffnotes ([guides.codepath.com](https://guides.codepath.com/android/Using-the-RecyclerView))

#### RecyclerView Margins

* android - How to add dividers and spaces between items in RecyclerView? - Stack Overflow ([stackoverflow.com](http://stackoverflow.com/questions/24618829/how-to-add-dividers-and-spaces-between-items-in-recyclerview/27037230#27037230))

### Controlling the back stack

Remove MainActivity from the back stack to avoid "Logging in" to previously entered passcodes.

In AndroidManifest.xml, add `android:noHistory="true"` for the MainActivity

However this makes the PasscodeActivity starting to stack up on itself. Fixed by adding ` android:launchMode="singleTop"` to the AndroidManifest.xml

### Floating labels and user input errors

* Android Floating Labels ([www.materialdoc.com](http://www.materialdoc.com/floating-label/))
* Text fields - Components - Google design guidelines ([material.google.com](https://material.google.com/components/text-fields.html#text-fields-floating-labels))
* Android Material Error Labels ([www.materialdoc.com](http://www.materialdoc.com/user-input-errors/))
* Errors - Patterns - Google design guidelines ([material.google.com](https://material.google.com/patterns/errors.html#errors-user-input-errors))


### Dialogs

* Dialogs | Android Developers ([developer.android.com](https://developer.android.com/guide/topics/ui/dialogs.html))
* Dialogs - Components - Google design guidelines ([material.google.com](https://material.google.com/components/dialogs.html))

### Persisting data with SQLite and ActiveAndroid

* Persisting Data to the Device | CodePath Android Cliffnotes ([guides.codepath.com](https://guides.codepath.com/android/Persisting-Data-to-the-Device#object-relational-mappers))
* ActiveAndroid Guide | CodePath Android Cliffnotes ([guides.codepath.com](https://guides.codepath.com/android/ActiveAndroid-Guide))
* Getting started · pardom/ActiveAndroid Wiki ([github.com](https://github.com/pardom/ActiveAndroid/wiki/Getting-started))


### Activity without Action Bar

In AndroidManifest.xml, add to any acitivity:

    android:theme="@style/AppTheme.NoActionBar"


### XOR ciphher

* XOR cipher - Wikipedia, the free encyclopedia ([en.wikipedia.org](https://en.wikipedia.org/wiki/XOR_cipher))
* c - How to decrypt simple XOR encryption - Stack Overflow ([stackoverflow.com](http://stackoverflow.com/questions/20579363/how-to-decrypt-simple-xor-encryption))
* security - What's wrong with XOR encryption? - Stack Overflow ([stackoverflow.com](http://stackoverflow.com/questions/1135186/whats-wrong-with-xor-encryption))
* encryption - Why is XOR used on Cryptography? - Stack Overflow ([stackoverflow.com](http://stackoverflow.com/questions/1379952/why-is-xor-used-on-cryptography))

### Uncategorized

* Add Multi-Density Images with SVGs | Android Studio ([developer.android.com](https://developer.android.com/studio/write/vector-asset-studio.html))
* Android SVG to VectorDrawable ([inloop.github.io](http://inloop.github.io/svg2android/))
* Tips and Tricks to Design with Pixel Perfection in Adobe Illustrator - Designmodo ([designmodo.com](http://designmodo.com/pixel-perfect-illustrator/))
* android - Different size of strings in the same TextView - Stack Overflow ([stackoverflow.com](http://stackoverflow.com/questions/16335178/different-size-of-strings-in-the-same-textview))
* futurice/android-best-practices: Do's and Don'ts for Android development, by Futurice developers ([github.com](https://github.com/futurice/android-best-practices))
* Android: Styling TextInputLayout - Specktre Blog ([blog.specktre.com](http://blog.specktre.com/blog/2015/11/23/android-styling-textinputlayout/))
