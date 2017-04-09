## how to make background shadow in android
* [Android LinearLayout : Add border with shadow around a linearLayout](http://stackoverflow.com/questions/24095223/android-linearlayout-add-border-with-shadow-around-a-linearlayout)

## how to create location in android
* [Making a Location object in Android with latitude and longitude values](http://stackoverflow.com/questions/17983865/making-a-location-object-in-android-with-latitude-and-longitude-values)

## how to rotate icon of marker in google maps with it's direction in android
* [Rotate marker based on driving direction](http://stackoverflow.com/questions/27092113/rotate-marker-based-on-driving-direction)
* [Rotate marker as per user direction on Google Maps V2 Android](http://stackoverflow.com/questions/20704834/rotate-marker-as-per-user-direction-on-google-maps-v2-android)


add recycle view in sdk 21
http://stackoverflow.com/questions/26094818/how-to-add-recycle-view-in-layout-xml

-----------------------------------------------------------------------------------------------------
open contact in phone contacts
http://stackoverflow.com/questions/4275678/how-to-make-phone-call-using-intent-in-android

------------------------------------------------------------------------------------------------
open map with location
http://stackoverflow.com/questions/2662531/launching-google-maps-directions-via-an-intent-on-android
http://stackoverflow.com/questions/13053352/android-how-to-launch-google-map-intent-in-android-app-with-certain-location

how to add intermediate points bettwen start address and depature address in implicit intent
https://developers.google.com/maps/documentation/android-api/intents



//                double latitude = 40.714728;
////                double longitude = -73.998672;
////                String label = "ABC Label";
////                String uriBegin = "geo:" + latitude + "," + longitude;
////                String query = latitude + "," + longitude + "(" + label + ")";
////                String encodedQuery = Uri.encode(query);
////                String uriString = uriBegin + "?q=" + encodedQuery + "&z=16";
////                Uri uri = Uri.parse(uriString);
////                Intent intent = new Intent(android.content.Intent.ACTION_VIEW, uri);
////                startActivity(intent);

----------------------------------------------------------------------------------------------------
Radious Circle around view
https://www.google.com.eg/?gfe_rd=cr&ei=7pxaWPO0C6yBtgemlIHoDA#q=how+to+make+xml+file+circle+radius+in+android
http://stackoverflow.com/questions/3185103/how-to-define-a-circle-shape-in-an-android-xml-drawable-file

-------------------------------------------------------------------------------------------------------------
android job queue 
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=android+priority+job+queue+tutorial
http://blog.gaku.net/how-to-return-process-result-with-android-job-queue/
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=android-priority-job+queue+example
http://www.danieldisu.com/2015/03/08/Android-Priority-Jobqueue-Otto/
https://github.com/yigit/android-priority-jobqueue
https://solidgeargroup.com/android-priority-job-queue-background-tasks
http://square.github.io/otto/
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+use+retrofit+2+in+asynctask
https://futurestud.io/tutorials/retrofit-synchronous-and-asynchronous-requests

------------------------------------------------------------------------------------------------------------------
how to make custom toolbar with back button in android
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how%20to%20make%20custom%20toolbar%20with%20back%20button%20in%20android
http://stackoverflow.com/questions/26651602/display-back-arrow-on-toolbar-android

//        Toolbar toolbar = (Toolbar) findViewById(R.id.toolbar);
//        setSupportActionBar(toolbar);
//        getSupportActionBar().setDisplayHomeAsUpEnabled(true);
//        getSupportActionBar().setDisplayShowHomeEnabled(true);
////        toolbar.setNavigationIcon();
//        toolbar.setNavigationOnClickListener(new View.OnClickListener() {
//            @Override
//            public void onClick(View v) {
//                //What to do on back clicked
//                StopDetailActivity.this.finish();
//            }
//        });

-------------------------------------------------------------------------------------------------------------------
how to set font auesome to imageview in adroid
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how%20to%20set%20font%20auesome%20to%20imageview%20in%20adroid
http://stackoverflow.com/questions/15210548/how-to-use-a-icons-and-symbols-from-font-awesome-on-native-android-application
https://code.tutsplus.com/tutorials/how-to-use-fontawesome-in-an-android-app--cms-24167

-----------------------------------------------------------------------------------------------------------------------------------
http://stackoverflow.com/questions/34411597/error-retrieving-parent-for-item-no-resource-found
http://stackoverflow.com/questions/32075498/error-retrieving-parent-for-item-no-resource-found-that-matches-the-given-name






Information:Gradle tasks [:app:generateDebugSources, :app:generateDebugAndroidTestSources, :app:mockableAndroidJar, :app:prepareDebugUnitTestDependencies]
Warning:Ignoring Android API artifact com.google.android:android:2.2.1 for debug
Warning:Ignoring Android API artifact com.google.android:android:2.2.1 for release
F:\NEW DISK\Programing\Android\Tawseela\Tracker\drivertrackapp\app\build\intermediates\res\merged\debug\values-v23\values-v23.xml
Error:(4) Error retrieving parent for item: No resource found that matches the given name 'android:TextAppearance.Material.Widget.Button.Inverse'.
Error:(34) Error retrieving parent for item: No resource found that matches the given name 'android:Widget.Material.Button.Colored'.
Error:(4) Error retrieving parent for item: No resource found that matches the given name 'android:TextAppearance.Material.Widget.Button.Inverse'.
Error:(34) Error retrieving parent for item: No resource found that matches the given name 'android:Widget.Material.Button.Colored'.
Error:Execution failed for task ':app:processDebugResources'.
> com.android.ide.common.process.ProcessException: Failed to execute aapt
Information:BUILD FAILED
Information:Total time: 53.174 secs
Information:5 errors
Information:2 warnings
Information:See complete output in console



<resources>
    <!--
    TODO: Before you run your application, you need a Google Maps API key.

    To get one, follow this link, follow the directions and press "Create" at the end:

    https://console.developers.google.com/flows/enableapi?apiid=maps_android_backend&keyType=CLIENT_SIDE_ANDROID&r=9A:F7:D0:58:AE:89:51:70:E1:FC:8B:FA:93:7D:C0:8D:D1:90:1C:15%3Bcom.tawseela.triptracker.Activity

    You can also add your credentials to an existing key, using this line:
    9A:F7:D0:58:AE:89:51:70:E1:FC:8B:FA:93:7D:C0:8D:D1:90:1C:15;com.tawseela.triptracker.Activity

    Alternatively, follow the directions here:
    https://developers.google.com/maps/documentation/android/start#get-key

    Once you have your key (it starts with "AIza"), replace the "google_maps_key"
    string in this file.
    -->
    <string name="google_maps_key" templateMergeStrategy="preserve" translatable="false">YOUR_KEY_HERE</string>
</resources>


-----------------------------------------------------------------------------------------------------------------------------------
how to make title of marker option of google maps always visible in android        but this isn't the requirement

http://stackoverflow.com/questions/14579426/google-android-maps-api-v2-show-marker-tittle-always
http://stackoverflow.com/questions/15132174/always-show-map-marker-title-in-android                    TTT

-------------------------------------------------------------------------------------------------------------------------------------------
how to add icon with number to marker in android
https://www.google.com.eg/?gfe_rd=cr&ei=FiNhWJuzGPHj8weigYbAAg#q=how+to+add+icon+with+number+to+marker+in+android
http://stackoverflow.com/questions/28311417/android-add-numbers-to-map-markers
http://stackoverflow.com/questions/14811579/how-to-create-a-custom-shaped-bitmap-marker-with-android-map-api-v2

-----------------------------------------------------------------------------------------------------------------------------
how to make direction of layout depend on language of setting in android
https://www.google.com.eg/?gfe_rd=cr&ei=JXpfWLjqO-jj8wf0sbXoDg#q=how+to+make+direction+of+layout+depend+on+language+of+setting+in+android
http://stackoverflow.com/questions/18628258/language-specific-layout-for-android

-----------------------------------------------------------------------------------------------------------------------------------------------------------
how to make slider button in android
https://www.google.com.eg/search?q=how+to+make+slider+button+in+android&oq=how+to+make+slider+button+in+android&aqs=chrome..69i57j0l5.885414j0j7&sourceid=chrome&ie=UTF-8
http://stackoverflow.com/questions/14910226/how-to-make-slide-to-unlock-button-in-android

--------------------------------------------------------------------------------------------------------------------------------
how to make scroll of recyclerview depend on scrollview
https://www.google.com.eg/?gfe_rd=cr&ei=FiNhWJuzGPHj8weigYbAAg#q=how+to+make+scroll+of+recyclerview+depend+on+scrollview
http://stackoverflow.com/questions/33143485/recyclerview-inside-scrollview-not-scrolling-smoothly
http://stackoverflow.com/questions/37301724/recyclerview-inside-nested-scrollview-scroll-but-does-not-fast-scroll-like-norma

------------------------------------------------------------------------------------------------------------------------
Retrofit vs volley
http://vickychijwani.me/retrofit-vs-volley/#1

--------------------------------------------------------------------------------------------------------------------------
how to use producer in otto bus in android
https://www.google.com.eg/?gfe_rd=cr&ei=5sdjWITRFKuGtgeJjLmYDg#q=how+to+use+producer+in+otto+bus+in+android
http://www.vogella.com/tutorials/JavaLibrary-EventBusOtto/article.html#ottoeventbus_whenouse
android multiline linearlayout
https://www.google.com.eg/?gfe_rd=cr&ei=krRrWNPAOc6s8weVi57gAw#q=android+multiline+linearlayout
http://stackoverflow.com/questions/25832582/android-linearlayout-with-multiple-rows
https://github.com/ApmeM/android-flowlayout

//        updatePassengerOptionIconTextview = (TextView) updatePassagerLayout.findViewById(R.id.optionIconTextview);
//        updatePassengerOptionTextTextview = (TextView) updatePassagerLayout.findViewById(R.id.optionTextTextview);
//        updatePassengerOptionIconTextview.setText(getResources().getString(R.string.fa_user_plus));
//        updatePassengerOptionIconTextview.setTypeface(FontManager.font);
//        updatePassengerOptionTextTextview.setText("تعديل الراكب");

----------------------------------------------------------------------------------------------------------------------------
how to add tokens to retrofit header
https://www.google.com.eg/?gfe_rd=cr&ei=tSNlWJz4EIeAgAb-uLzADQ#q=how+to+add+tokens+to+retrofit+header
https://futurestud.io/tutorials/retrofit-2-manage-request-headers-in-okhttp-interceptor

-------------------------------------------------------------------------------------------------------------------------------
Usefull Info
how to make extend to interface in java
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how%20to%20make%20extend%20to%20interface%20in%20java
http://stackoverflow.com/questions/10227410/interface-extends-another-interface-but-implements-its-methods

how to make produce with otto but to all application in android
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+make+produce+with+otto+but+to+all+application+in+android
https://www.ekreative.com/blog/how-to-use-retrofit-and-otto-for-android-networking

--------------------------------------------------------------------------------------------------------------------------------------
how to make linearlayout make new row when reach end of row
https://www.google.com.eg/?gfe_rd=cr&ei=krRrWNPAOc6s8weVi57gAw#q=how+to+make+linearlayout+make+new+row+when+reach+end+of+row
http://stackoverflow.com/questions/6996837/android-multi-line-linear-layout

---------------------------------------------------------------------------------------------------------------------------------
Custom attriputes that eng tysseer told me to use it on trip in progress in part more option
https://developer.android.com/training/improving-layouts/reusing-layouts.html
https://developer.android.com/training/custom-views/create-view.html#applyattr
http://stackoverflow.com/questions/8834898/what-is-the-purpose-of-androids-merge-tag-in-xml-layouts

---------------------------------------------------------------------------------------------------------------------------------------
Swipe Button
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+make+swipe+button+in+android
https://www.sitepoint.com/creating-an-ios-style-swipe-button-for-android/     TTT like library


swipe button libraries in android         (WOW Library)
https://www.google.com.eg/?gfe_rd=cr&ei=Zr5sWI_tD8Ks8wfopp2YCA#q=swipe+button+libraries+in+android
https://android-arsenal.com/tag/13
------------------------------------------------------------------------------------------------------------
how to make padding to thumb in seekbar
http://stackoverflow.com/questions/6491266/android-seekbar-clipped-thumb   TTT
http://stackoverflow.com/questions/37644527/unwanted-padding-in-android-seekbar   Bad way 


-------------------------------------------------------------------------------------------------------------------------

how to make multi click listions in recycle adaptor
https://www.google.com.eg/?gfe_rd=cr&ei=li1tWJXWE9Cs8wetoKC4Cw#q=how+to+make+multi+click+listions+in+recycle+adaptor

http://stackoverflow.com/questions/24471109/recyclerview-onclick
http://stackoverflow.com/questions/30284067/handle-button-click-inside-a-row-in-recyclerview

http://stacktips.com/tutorials/android/android-recyclerview-example
https://github.com/StackTipsLab/Android-RecyclerView-Example/blob/master/app/src/main/java/com/stacktips/recyclerview/MyRecyclerViewAdapter.java

-----------------------------------------------------------------------------------------------------------

how to make nav buttons in the bottom of activity
https://www.google.com.eg/?gfe_rd=cr&ei=BgNtWLiEIsms8wf51524BA#q=how+to+make+nav+buttons+in+the+bottom+of+activity
http://stackoverflow.com/questions/27482012/how-to-show-action-items-at-the-bottom-using-toolbar

---------------------------------------------------------------------------------------------------------------------------

how to create drawable of font 
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how%20to%20create%20drawable%20of%20font%20awesome

https://github.com/mikepenz/Android-Iconics

http://stackoverflow.com/questions/18074919/actionbar-seticon-with-font-awesome
https://github.com/devunwired/textdrawable


----------------------------------------------------------------------------------------------------------------------------------------
This Activity already has an action bar supplied by the window decor
https://www.google.com.eg/search?q=This+Activity+already+has+an+action+bar+supplied+by+the+window+decor&oq=This+Activity+already+has+an+action+bar+supplied+by+the+window+decor&aqs=chrome..69i57j0l2.359j0j7&sourceid=chrome&ie=UTF-8
http://stackoverflow.com/questions/26515058/this-activity-already-has-an-action-bar-supplied-by-the-window-decor


https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=dagger%202%20android%20tutorial
https://code.tutsplus.com/tutorials/dependency-injection-with-dagger-2-on-android--cms-23345
-----------------------------------------------------------------------------------------------------------------------------------------
how to export android project to jar
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how%20to%20export%20android%20project%20to%20jar
http://stackoverflow.com/questions/14251788/android-export-android-project-as-jar
https://developer.android.com/studio/tools/sdk/eclipse-adt.html
http://www.vogella.com/tutorials/AndroidLibraryProjects/article.html
-----------------------------------------------------------------------------------------------------------------------------------------------------
Error:com.android.builder.internal.aapt.AaptException: Failed to crunch file F:\NEW DISK\Programing\Android\Tawseela\network-layer-module\OrganizationAdmin\com.tawseela.networklibrary\build\intermediates\exploded-aar\com.android.support\appcompat-v7\23.4.0\res\drawable-xhdpi-v4\abc_list_selector_disabled_holo_light.9.png into F:\NEW DISK\Programing\Android\Tawseela\network-layer-module\OrganizationAdmin\com.tawseela.networklibrary\build\intermediates\res\merged\androidTest\debug\drawable-xhdpi-v4\abc_list_selector_disabled_holo_light.9.png
https://www.google.com.eg/search?q=Error%3Acom.android.builder.internal.aapt.AaptException%3A+Failed+to+crunch+file+F%3A%5CNEW+DISK%5CPrograming%5CAndroid%5CTawseela%5Cnetwork-layer-module%5COrganizationAdmin%5Ccom.tawseela.networklibrary%5Cbuild%5Cintermediates%5Cexploded-aar%5Ccom.android.support%5Cappcompat-v7%5C23.4.0%5Cres%5Cdrawable-xhdpi-v4%5Cabc_list_selector_disabled_holo_light.9.png+into+F%3A%5CNEW+DISK%5CPrograming%5CAndroid%5CTawseela%5Cnetwork-layer-module%5COrganizationAdmin%5Ccom.tawseela.networklibrary%5Cbuild%5Cintermediates%5Cres%5Cmerged%5CandroidTest%5Cdebug%5Cdrawable-xhdpi-v4%5Cabc_list_selector_disabled_holo_light.9.png&oq=Error%3Acom.android.builder.internal.aapt.AaptException%3A+Failed+to+crunch+file+F%3A%5CNEW+DISK%5CPrograming%5CAndroid%5CTawseela%5Cnetwork-layer-module%5COrganizationAdmin%5Ccom.tawseela.networklibrary%5Cbuild%5Cintermediates%5Cexploded-aar%5Ccom.android.support%5Cappcompat-v7%5C23.4.0%5Cres%5Cdrawable-xhdpi-v4%5Cabc_list_selector_disabled_holo_light.9.png+into+F%3A%5CNEW+DISK%5CPrograming%5CAndroid%5CTawseela%5Cnetwork-layer-module%5COrganizationAdmin%5Ccom.tawseela.networklibrary%5Cbuild%5Cintermediates%5Cres%5Cmerged%5CandroidTest%5Cdebug%5Cdrawable-xhdpi-v4%5Cabc_list_selector_disabled_holo_light.9.png&aqs=chrome..69i57j69i58.724j0j7&sourceid=chrome&ie=UTF-8
http://stackoverflow.com/questions/30764604/execution-failed-for-task-appmergedebugresources-crunching-cruncher-png-fa/36069537
----------------------------------------------------------------------------------------------------------------------------------------------------------
how to import aar file in android studio
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+import+aar+file+in+android+studio
http://stackoverflow.com/questions/16682847/how-to-manually-include-external-aar-package-using-new-gradle-android-build-syst
-----------------------------------------------------------------------------------------------------------------------------------------------------------
how to add submodule to android project in android studio
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how%20to%20add%20submodule%20to%20android%20project%20in%20android%20studio
http://stackoverflow.com/questions/17479076/android-studio-add-external-project-to-build-gradle
------------------------------------------------------------------------------------------------------------------------------------------------------------
gradle for java web-socketing lib
https://clojars.org/org.java-websocket/java-websocket
---------------------------------------------------------------------------------
https://www.google.com.eg/search?q=Error%3AFailed+to+resolve%3A+org.java-websocket%3Ajava-websocket%3A1.3.1+<a+href%3D"openFile%3AF%3A%2FNEW+DISK%2FPrograming%2FAndroid%2FTawseela%2FTry%2FWebSocketingDemo1%2Fapp%2Fbuild.gradle">Open+File<%2Fa><br><a+href%3D"open.dependency.in.project.structure">Show+in+Project+Structure+dialog<%2Fa>&oq=Error%3AFailed+to+resolve%3A+org.java-websocket%3Ajava-websocket%3A1.3.1+<a+href%3D"openFile%3AF%3A%2FNEW+DISK%2FPrograming%2FAndroid%2FTawseela%2FTry%2FWebSocketingDemo1%2Fapp%2Fbuild.gradle">Open+File<%2Fa><br><a+href%3D"open.dependency.in.project.structure">Show+in+Project+Structure+dialog<%2Fa>&aqs=chrome..69i57j69i58.389j0j7&sourceid=chrome&ie=UTF-8#q=Error:Failed+to+resolve:+org.java-websocket:java-websocket:1.3.1
Error:Failed to resolve: org.java-websocket:java-websocket:1.3.1
https://github.com/SignalR/java-client/issues/60
--------------------------------------------------------------------------------------
how to make shadow in android
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+make+shadow+in+android&*
http://stackoverflow.com/questions/15333529/how-to-provide-shadow-to-button
http://inloop.github.io/shadow4android/
https://github.com/Devlight/ShadowLayout
https://slothdevelopers.wordpress.com/2014/05/22/shadow-effect-with-custom-shapes/
https://github.com/Devlight/ShadowLayout/issues/5

---------------------------------------------------------------------------------------
how to make slider in android
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how%20to%20make%20slider%20in%20android&*
http://www.androidhive.info/2016/05/android-build-intro-slider-app/

----------------------------------------------------------------------------------------
wow plugin with butter knife
https://github.com/avast/android-butterknife-zelezny
https://github.com/avast/android-butterknife-zelezny/issues/6
-------------------------------------------------------------------------------------------
start activity with spreading animation example
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=start+activity+with+spreading+animation+example&*
http://stackoverflow.com/questions/16648279/start-activity-with-left-to-right-mode
http://stackoverflow.com/questions/10191630/how-to-animate-activity-from-center-of-screen-and-then-spread-to-full-screen



activity circle animation spread in android
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=activity+circle+animation+spread+in+android&*
http://stackoverflow.com/questions/30958834/circular-reveal-transition-for-new-activity



-------------------------------------------------------------------------------------------------
how to add done button in keyboard in android
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how%20to%20add%20done%20button%20in%20keyboard%20in%20android&*
http://stackoverflow.com/questions/1919742/how-do-i-make-an-android-editview-done-button-and-hide-the-keyboard-when-click
--------------------------------------------------------------------------------------------------
Error:(264) Apostrophe not preceded by \ (in Sorry, this code doesn't exist)
https://www.google.com.eg/search?q=Error%3A(264)+Apostrophe+not+preceded+by+%5C+(in+Sorry%2C+this+code+doesn%27t+exist)&oq=Error%3A(264)+Apostrophe+not+preceded+by+%5C+(in+Sorry%2C+this+code+doesn%27t+exist)&aqs=chrome..69i57j69i58.521j0j7&sourceid=chrome&ie=UTF-8
http://stackoverflow.com/questions/15705647/apostrophe-not-preceded-by

---------------------------------------------------------------------------------------------------------
findViewByPosition return null
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=findViewByPosition%20return%20null&*
http://stackoverflow.com/questions/37486354/why-findviewbyposition-of-recyclerview-returns-null-only-somethimes
------------------------------------------------------------------------------------------------------------
slack-redir.netjava.lang.NoSuchMethodError: android.content.Context.getColor
https://www.google.com.eg/search?q=slack-redir.netjava.lang.NoSuchMethodError%3A+android.content.Context.getColor&oq=slack-redir.netjava.lang.NoSuchMethodError%3A+android.content.Context.getColor&aqs=chrome..69i57.1168j0j7&sourceid=chrome&ie=UTF-8
http://stackoverflow.com/questions/32643596/i-upgraded-android-from-targetsdk-22-to-23-and-im-getting-a-nosuchmethoderror
---------------------------------------------------------------------------

how to add theme to edittext
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how%20to%20add%20theme%20to%20edittext&*
http://stackoverflow.com/questions/10903647/set-a-consistent-style-to-all-edittext-for-e-g

------------------------------------------------------------------------------

how to make search in recycler view with implement filterable
http://stackoverflow.com/questions/29792187/add-a-search-filter-on-recyclerview-with-cards
https://www.studytutorial.in/android-search-to-recyclerview-tutorial

--------------------------------------------------------------------------------

how to get center location of google map in android
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+get+center+location+of+google+map+in+android&*
http://stackoverflow.com/questions/13904505/how-to-get-center-of-map-for-v2-android-maps

------------------------------------------------------------------------------------

how to disappear keyboard in android
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+disappear+keyboard+in+android&*
http://stackoverflow.com/questions/1109022/close-hide-the-android-soft-keyboard

-------------------------------------------------------------------------------------

how to change back icon in actionbar
https://www.google.com.eg/search?q=This+Activity+already+has+an+action+bar+supplied+by+the+window+decor.&oq=This+Activity+already+has+an+action+bar+supplied+by+the+window+decor.&aqs=chrome..69i57j0l4.275j0j4&sourceid=chrome&ie=UTF-8#q=how+to+change+back+icon+in+actionbar&*
http://stackoverflow.com/questions/9252354/how-to-customize-the-back-button-on-actionbar

--------------------------------------------------------------------------------------

how to pass color to drawable file from xml layout in android
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+pass+color+to+drawable+file+from+xml+layout+in+android&*
http://stackoverflow.com/questions/7164630/how-to-change-shape-color-dynamically
http://stackoverflow.com/questions/15127351/how-to-change-color-of-drawable-shapes-in-android

----------------------------------------------------------------------------------------

how to write notification number in menu item in android
https://www.google.com.eg/?gfe_rd=cr&ei=uIi5WIOwNKHc8AfdpZ2QDQ#q=how+to+write+notification+number+in+menu+item+in+android&*
http://stackoverflow.com/questions/13560526/how-to-implement-dynamic-values-on-menu-item-in-android
http://stackoverflow.com/questions/13288989/how-to-get-text-on-an-actionbar-icon/16648170#16648170

-----------------------------

how to make activity title in center
https://www.google.com.eg/?gfe_rd=cr&ei=tLm5WLWtA6Lc8Aez06L4DA#q=how+to+make+activity+title+in+center&*
http://stackoverflow.com/questions/5347341/how-to-align-center-the-title-or-label-in-activity

----------------------------------------

handle back press in android
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=handle%20back%20press%20in%20android&*
http://stackoverflow.com/questions/5312334/how-to-handle-back-button-in-activity

---------------------------------------

how to use custom font in android
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how%20to%20use%20custom%20font%20in%20android&*
http://stackoverflow.com/questions/27588965/how-to-use-custom-font-in-android-studio

---------------------------------------

how to remove focus from component in anroid
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how%20to%20remove%20focus%20from%20component%20in%20anroid&*
http://stackoverflow.com/questions/6117967/how-to-remove-focus-without-setting-focus-to-another-control

-------------------------------------

how to rotate drawable of button in android 
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+rotate+drawable+of+button+in+android+&*
http://stackoverflow.com/questions/4763103/rotating-a-drawable-in-android

-----------------------------------------

how to make focusable listener in edittext
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+make+focusable+listener+in+edittext&*
http://stackoverflow.com/questions/7397391/event-for-handling-the-focus-of-the-edittext

-------------------------------------------

how to make custom layout in android
https://www.tutorialspoint.com/android/create_custom_attributes_for_custom_component.htm

------------------------------------------

how to set typeface to view in android
https://www.google.com.eg/search?q=how+to+set+typeface+to+view+in+android&oq=how+to+set+typeface+to+view+in+android&aqs=chrome..69i57.403j0j7&sourceid=chrome&ie=UTF-8
Set font for all textViews in activity?
http://stackoverflow.com/questions/10766716/set-font-for-all-textviews-in-activity

how to get font family in android
How to get the fontFamily name from TextView?
http://stackoverflow.com/questions/37137234/how-to-get-the-fontfamily-name-from-textview

-----------------------------------------

how to make button with text and image in android
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+make+button+with+text+and+image+in+android&*
http://stackoverflow.com/questions/22966143/android-button-with-icon-and-text

------------------------------------------
update drawable of icon in button from activty

   if (Locale.getDefault().getDisplayLanguage().equals(Constant.arabicLanguage)) {
            Bitmap bmpOriginal = BitmapFactory.decodeResource(this.getResources(), R.mipmap.chevron_right);
            Bitmap bmResult = Bitmap.createBitmap(bmpOriginal.getWidth(), bmpOriginal.getHeight(), Bitmap.Config.ARGB_8888);
            Canvas tempCanvas = new Canvas(bmResult);
            tempCanvas.rotate(180, bmpOriginal.getWidth() / 2, bmpOriginal.getHeight() / 2);
            tempCanvas.drawBitmap(bmpOriginal, 0, 0, null);
            Drawable drawable = new BitmapDrawable(getResources(), bmResult);
            start_button.setCompoundDrawablesRelativeWithIntrinsicBounds(null, null,drawable, null);
        }
		
------------------------------------------		

how to change color of loader progress bar in android
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+change+color+of+loader+progress+bar+in+android&*
http://stackoverflow.com/questions/31077338/how-to-change-the-color-of-the-progress-bar-in-android-i-tried-one-way-and-it
http://stackoverflow.com/questions/2020882/how-to-change-progress-bars-progress-color-in-android

-------------------------------------------
how to convert my location button to float action button in google maps in android
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+convert+my+location+button+to+float+action+button+in+google+maps+in+android&*
https://developers.google.com/maps/documentation/android-api/location
https://developers.google.com/android/reference/com/google/android/gms/maps/GoogleMap.OnMyLocationButtonClickListener
https://developer.android.com/training/location/receive-location-updates.html

----------------------------------------

***************************************************  Place Search  ****************************************************************
how to search for place by name in google maps in android
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+search+for+place+by+name+in+google+maps+in+android&*

 * https://developers.google.com/places/android-api/ 
 *https://developers.google.com/places/android-api/autocomplete#get_place_predictions_programmatically
 
 ---------------------------------------------------
 couldnot find PlaceAutocompleteFragment 
 https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=couldnot+find+PlaceAutocompleteFragment+&*
 http://stackoverflow.com/questions/34635963/how-can-i-make-the-placeautocompletefragment-resolved
 
 ---------------------------------------------------
 
 place autocomplete fragment does not get any place
 https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=place+autocomplete+fragment+does+not+get+any+place&*
 http://codetheory.in/google-place-api-autocomplete-service-in-android-application/
 
 

-----------------------------------------

floating action button is always on top
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=floating+action+button+is+always+on+top&*
http://stackoverflow.com/questions/35625429/floating-action-button-always-displays-on-top

-----------------------------------------

Google Map Demo

how to zoom to current location in google maps in android
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+zoom+to+current+location+in+google+maps+in+android&*
http://stackoverflow.com/questions/33739971/how-to-show-my-current-location-in-google-map-android-using-google-api-client


--------------------------------------------- 

how to update edittext while user typing in andorid
https://www.google.com.eg/search?q=how+to+update+edittext+while+user+typing+in+andorid&oq=how+to+update+edittext+while+user+typing+in+andorid&aqs=chrome.0.69i59.1933j0j7&sourceid=chrome&ie=UTF-8
 http://stackoverflow.com/questions/10862657/edittext-change-text-while-typing
 
 ---------------------------------------------
 
 how to make activity close with transition from right to left
 https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+make+activity+close+with+transition+from+right+to+left&*
http://stackoverflow.com/questions/26431017/how-to-achieve-right-to-left-animation-to-start-the-activity

-----------------------------------------------
how to remove shadow from button after adding shape xml file
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+remove+shadow+from+button+after+adding+shape+xml+file&*

http://stackoverflow.com/questions/28756035/how-to-remove-button-shadow-android
style="?android:attr/borderlessButtonStyle"

http://stackoverflow.com/questions/28744659/removing-the-shadow-on-an-android-button
android:stateListAnimator="@null"

-----------------------------------------------

android download file tutorial
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=android+download+file+tutorial&*
https://www.androidtutorialpoint.com/networking/android-download-manager-tutorial-download-file-using-download-manager-internet/

  // Notify user when download is completed
        // (Seems to be available since Honeycomb only)
        request.setNotificationVisibility(DownloadManager.Request.VISIBILITY_VISIBLE_NOTIFY_COMPLETED);

------------------------------------------------

how to dismiss AlertDialog 
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+dismiss+AlertDialog+&*
http://stackoverflow.com/questions/14853325/how-to-dismiss-alertdialog-in-android
DialogInterface.cancel() , DialogInterface.dismiss

------------------------------------------------

how to download pdf and open it in android example
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+download+pdf+and+open+it+in+android+example&*

http://www.androidhive.info/2012/04/android-downloading-file-by-showing-progress-bar/
http://zacktutorials.blogspot.com.eg/2014/07/android-downloading-and-viewing-pdf.html

---------------------------------------------------

how to open downloaded file after downloaded
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+open+downloaded+file+after+downloaded&*
http://stackoverflow.com/questions/38686681/open-a-downloaded-file-after-downloading-in-android

----------------------------------------------------

getting download file path in download managrer start with file///
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=getting+download+file+path+in+download+managrer+start+with+file///&*
http://stackoverflow.com/questions/14364091/retrieve-file-path-from-caught-downloadmanager-intent (Lead To Use Content Resolver)

Get DownloadManager current finished download path
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=Get+DownloadManager+current+finished+download+path&*
http://stackoverflow.com/questions/7239996/android-downloadmanager-api-opening-file-after-download answer(3) (Content Resolver)

--------------------------------------------------

how to open dowmloaded file in android
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+open+dowmloaded+file+in+android&*
http://stackoverflow.com/questions/11285235/how-to-dismiss-alertdialog-builder
http://stackoverflow.com/questions/31377367/how-to-open-downloaded-file-in-android-with-default-availabe-application-in-andr


--------------------------------------------------

how to call startanimation in andorid
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+call+startanimation+in+andorid&*
http://stackoverflow.com/questions/7289827/how-to-start-animation-immediately-after-oncreate

----------------------------------------------------

how to shake layout in android
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+shake+layout+in+android&*

http://stackoverflow.com/questions/14680338/how-can-i-make-vibrate-animation-for-imageview (reference link 2)
http://stackoverflow.com/questions/10455596/how-do-i-make-an-image-shake-wiggle-when-clicked/10535938#10535938 (link 2 answer 9)
 <translate
        android:fromXDelta="-10"
        android:toXDelta="10"
        android:repeatCount="5"
        android:repeatMode="reverse"
        android:interpolator="@android:anim/linear_interpolator"
        android:duration="70" />

--------------------------------------------------

no permission to write to /storage/emulated/0/download
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=no+permission+to+write+to+/storage/emulated/0/download&*
http://stackoverflow.com/questions/40514335/download-manager-android-permissions-error-write-external-storage

--------------------------------------------------

Already managing a GoogleApiClient with id 0
https://www.google.com.eg/?gfe_rd=cr&ei=oYbSWPu-A6jH8AfYpYKgDw#q=Already+managing+a+GoogleApiClient+with+id+0&*
http://stackoverflow.com/questions/36105118/already-managing-a-googleapiclient-with-id-0-in-fragment

--------------------------------------------------

splash activity take long time
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=splash+activity+take+long+time&*
https://www.bignerdranch.com/blog/splash-screens-the-right-way/

http://stackoverflow.com/questions/5486789/how-do-i-make-a-splash-screen (another solution)

-------------------------------------------------

how to add multiline text and done button to edittext in android
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+add+multiline+text+and+done+button+to+edittext+in+android&*
http://stackoverflow.com/questions/36338563/how-to-implement-multiline-edittext-with-actiondone-button-without-enter-button

-------------------------------------------------

can we use dp in font in android
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=can+we+use+dp+in+font+in+android&*
http://stackoverflow.com/questions/7107920/why-should-we-use-sp-for-font-sizes-in-android

-------------------------------------------------

Fullscreen Activity in Android?
http://stackoverflow.com/questions/2868047/fullscreen-activity-in-android

------------------------------------------------

static variable garbage collection android 
https://www.google.com.eg/?gfe_rd=cr&ei=ouTYWJj_BqTH8AePxJuwCw#q=static+variable+garbage+collection+android+&*
http://stackoverflow.com/questions/19824691/is-it-possible-for-android-vm-to-garbage-collect-static-variables-without-killin

------------------------------------------------
circular reveal animation android
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=circular+reveal+animation+android&*
https://medium.com/@daniele.orlando/beautiful-circular-reveal-animation-on-android-1b5aaca2dd1f

http://stackoverflow.com/questions/30958834/circular-reveal-transition-for-new-activity

------------------------------------------------

how to make circular reveal animation to activity in android
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+make+circular+reveal+animation+to+activity+in+android&*
http://stackoverflow.com/questions/30958834/circular-reveal-transition-for-new-activity

-----------------------------------------------

how to make button circular reveal in andriod
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+make+button+circular+reveal+in+andriod&*
https://guides.codepath.com/android/Circular-Reveal-Animation

-----------------------------------------------
Good tutorial

mvp
https://lorentzos.com/mvp-and-rxjava-9dfcbe79bf77
http://macoscope.com/blog/model-view-presenter-architecture-in-android-applications/

-------------------------------------------------

opening maps activity take more time in android
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=opening+maps+activity+take+more+time+in+android&*
http://stackoverflow.com/questions/26178212/first-launch-of-activity-with-google-maps-is-very-slow

-------------------------------------------------

changing text while typing on edittext switch keyboard from number mode
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=changing+text+while+typing+on+edittext+switch+keyboard+from+number+mode&*
http://stackoverflow.com/questions/3544214/edittext-with-number-keypad-by-default-but-allowing-alphabetic-characters

how to prevent soft keyboard to switch to alphaptic mode after settext in edittext
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+prevent+soft+keyboard+to+switch+to+alphaptic+mode+after+settext+in+edittext&*
http://stackoverflow.com/questions/26365808/edittext-settext-changes-the-keyboard-type-to-default-from-123-to-abc/26373852

-------------------------------------------------

Twitter like Animation for an Android ImageView?
http://stackoverflow.com/questions/32562549/twitter-like-animation-for-an-android-imageview

-------------------------------------------------

how to change shadow color of app bar layout

Add elevation/shadow on toolbar for pre-lollipop devices
http://stackoverflow.com/questions/31115531/add-elevation-shadow-on-toolbar-for-pre-lollipop-devices

------------------------------------------------

what is the difference between debug, main and release in android
https://www.google.com.eg/?gfe_rd=cr&ei=QOHgWIXAJInSXsWwq8gK#q=what+is+the+difference+between+debug,+main+and+release+in+android&*
http://stackoverflow.com/questions/21880106/what-is-difference-between-debug-keystore-and-release-keystore-in-android

-----------------------------------------------

how to decrease speed of set current item in viewpager in android
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+decrease+speed+of+set+current+item+in+viewpager+in+android&*
http://stackoverflow.com/questions/10812009/change-viewpager-animation-duration-when-sliding-programmatically

----------------------------------------------

how to make animation in viewpager in android
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+make+animation+in+viewpager+in+android&*
http://stackoverflow.com/questions/23129847/android-viewpager-with-different-animation-like-zoom-in-fade-etc

----------------------------------------------

how to make aniation in recyclerview
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+make+aniation+in+recyclerview&*
http://frogermcs.github.io/instamaterial-recyclerview-animations-done-right/ (BOF)
http://stackoverflow.com/questions/26724964/how-to-animate-recyclerview-items-when-they-appear

----------------------------------------------

how to make recycler view items animatie sequenical
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+make+recycler+view+items+animatie+sequenical&*
https://gist.github.com/kosiara/b5fcf5910fbdd37b1222

-----------------------------------------------

how to make alpha animation programmatically in android (way to make animation programatically)
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+make+alpha+animation+programmatically+in+android&*
Fade In Fade Out Android Animation in Java
http://stackoverflow.com/questions/6796139/fade-in-fade-out-android-animation-in-java

------------------------------------------------------

how to add margin to last row in recylerview in android
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+add+margin+to+last+row+in+recylerview+in+android
http://stackoverflow.com/questions/30866106/android-add-spacing-below-last-element-in-recyclerview-with-gridlayoutmanager

Just add a padding and set android:clipToPadding="false"
<RecyclerView
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:paddingBottom="8dp"
    android:clipToPadding="false" />

--------------------------------------------------------
	
Problems on fast scroll in recyclerview animation
	https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=recyclerview+animation+libraries&*
	http://stackoverflow.com/questions/26724964/how-to-animate-recyclerview-items-when-they-appear
	
--------------------------------------------------------

how to make scroll lisitoner to scrollview in android
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+make+scroll+lisitoner+to+scrollview+in+android
http://stackoverflow.com/questions/10713312/can-i-have-onscrolllistener-for-a-scrollview

-------------------------------------------------------

how to make action done to multiline edititext in android
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+make+action+done+to+multiline+edititext+in+android
http://stackoverflow.com/questions/5014219/multiline-edittext-with-done-softinput-action-label-on-2-3

-------------------------------------------------------

how to change color of box of checkbox in android
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+change+color+of+box+of+checkbox+in+android
http://stackoverflow.com/questions/5854047/how-to-change-the-color-of-a-checkbox

--------------------------------------------------------

how to set never shown again in alert daialog in android
https://www.google.com.eg/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=how+to+set+never+shown+again+in+alert+daialog+in+android
http://stackoverflow.com/questions/9550039/how-to-make-a-do-not-ask-me-again-dialog-pop-up-box-android

---------------------------------------------------------











package com.tawseela.eazy.ui.activity.routeActivity;

import android.content.Intent;
import android.os.Bundle;
import android.support.design.widget.AppBarLayout;
import android.support.v7.app.AppCompatActivity;
import android.support.v7.widget.LinearLayoutManager;
import android.support.v7.widget.RecyclerView;
import android.support.v7.widget.Toolbar;
import android.text.Editable;
import android.text.TextWatcher;
import android.view.MenuItem;
import android.view.View;
import android.view.animation.Animation;
import android.widget.Button;
import android.widget.EditText;
import android.widget.FrameLayout;
import android.widget.ProgressBar;
import android.widget.RelativeLayout;
import android.widget.TextView;

import com.gigamole.library.ShadowLayout;
import com.tawseela.eazy.R;
import com.tawseela.eazy.tawseelamodule.constant.Constant;
import com.tawseela.eazy.ui.layoutHelper.UiHelper;
import com.tawseela.eazy.tawseelamodule.network.local.dto.StudentDto;
import com.tawseela.eazy.tawseelamodule.network.local.model.Route;
import com.tawseela.eazy.ui.activity.baseActivity.BaseActivity;

import butterknife.BindView;
import butterknife.ButterKnife;

public class RouteActivity extends BaseActivity implements
        RouteActivityContract.View,
        View.OnClickListener {

    public static void start(AppCompatActivity appCompatActivity, StudentDto studentDto) {
        Intent starter = new Intent(appCompatActivity, RouteActivity.class);
        starter.putExtra(Constant.studentDtoKey, studentDto);
        appCompatActivity.startActivity(starter);
        appCompatActivity.overridePendingTransition(R.anim.forward_enter, R.anim.forward_exit);
    }

    RoutesAdaptor routesAdaptor;
    LinearLayoutManager linearLayoutManager;
    RouteActivityContract.Presenter routeActivityPresenter;
    Route selectedRoute = null;
    float selectedRoute_Y = 0;
    boolean updateRouteLayoutMarginFlag = true;
    boolean animationPermissionFlag = true;

    @BindView(R.id.activity_route_frameLayout)
    FrameLayout activityRouteFrameLayout;
    @BindView(R.id.student_name_textView)
    TextView studentNameTextView;
    @BindView(R.id.school_name_textView)
    TextView schoolNameTextView;
    @BindView(R.id.routes_recycleView)
    RecyclerView routesRecycleView;
    @BindView(R.id.search_editText)
    EditText searchEditText;
    @BindView(R.id.confirm_button)
    Button confirmButton;
    @BindView(R.id.transparent_view)
    View transparentView;
    @BindView(R.id.route_row_layout)
    RelativeLayout routeRowLayout;
    @BindView(R.id.toolbar)
    Toolbar toolbar;
    @BindView(R.id.route_name_textView)
    TextView routeNameTextView;
    @BindView(R.id.route_description_textView)
    TextView routeDescriptionTextView;
    @BindView(R.id.route_price_textView)
    TextView routePriceTextView;
    @BindView(R.id.progressBar)
    ProgressBar progressBar;
    @BindView(R.id.appBar)
    AppBarLayout appBarLayout;
    @BindView(R.id.shadow_layout)
    ShadowLayout shadowLayout;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_route);
        ButterKnife.bind(this);
        routeActivityPresenter = new RouteActivityPresenter(this);
        routeActivityPresenter.initialize();
        initializeView();
    }

    @Override
    protected void onStart() {
        super.onStart();
        routeActivityPresenter.sendGetRoutesRequest(studentDto.getStudent().getSchoolId());
    }


    @Override
    protected void onResume() {
        super.onResume();
        routeActivityPresenter.resume();
    }

    @Override
    protected void onPause() {
        super.onPause();
        routeActivityPresenter.pause();
    }

    @Override
    protected void onStop() {
        super.onStop();
        backAction(false);
        routesAdaptor.clear();
    }

    @Override
    public boolean onOptionsItemSelected(MenuItem item) {
        switch (item.getItemId()) {
            case android.R.id.home:
                this.finish();
                overridePendingTransition(R.anim.backward_enter, R.anim.backward_exit);
                return true;
            default:
                return super.onOptionsItemSelected(item);
        }


    }

    @Override
    public void onBackPressed() {
        if (transparentView.getVisibility() == View.VISIBLE) {
            backAction(true);
        } else {
            this.finish();
            overridePendingTransition(R.anim.backward_enter, R.anim.backward_exit);
        }
    }

    @Override
    public void initializeView() {
        mUtilites.overrideFont(getBaseContext(), activityRouteFrameLayout);
        UiHelper.updateActionBar(this, toolbar);
        UiHelper.rotateButtonDrawable(getBaseContext(), R.drawable.chevron_right, mUtilites.rotation, confirmButton);

        routesRecycleView.setHasFixedSize(true);
        linearLayoutManager = new LinearLayoutManager(getBaseContext());
        routesRecycleView.setLayoutManager(linearLayoutManager);
        routesAdaptor = new RoutesAdaptor(this);
        routesRecycleView.setAdapter(routesAdaptor);
        searchEditText.addTextChangedListener(new TextWatcher() {
            @Override
            public void beforeTextChanged(CharSequence s, int start, int count, int after) {

            }

            @Override
            public void onTextChanged(CharSequence s, int start, int before, int count) {
                routesAdaptor.getFilter().filter(s.toString());
            }

            @Override
            public void afterTextChanged(Editable s) {

            }
        });
        transparentView.setOnClickListener(this);
        confirmButton.setOnClickListener(this);
        schoolNameTextView.setText(studentDto.getStudent().getSchoolName());
        studentNameTextView.setText(studentDto.getStudent().getStudentName());
    }

    @Override
    public void updateProgressBarVisibility(int mode) {
        progressBar.setVisibility(mode);
    }

    @Override
    public void updateView(Route route, int adaptorPosition, float y) {
        if (updateRouteLayoutMarginFlag) {
            updateRouteLayoutMarginFlag = false;
            FrameLayout.LayoutParams layoutParams = (FrameLayout.LayoutParams) routeRowLayout.getLayoutParams();
            layoutParams.setMargins(0, appBarLayout.getBottom() + 10, 0, 0);
        }
        updateTransparentLayoutVisibility(View.VISIBLE);
        selectedRoute_Y = y;
        routeRowLayout.startAnimation(UiHelper.fadeTranslationAnimation(
                y,
                0,
                0,
                1,
                0,
                Constant.ROUTE_CARD_TRANSLATION_DURATION,
                Constant.FADE_DURATION));
        shadowLayout.startAnimation(UiHelper.fadeTranslationAnimation(
                y,
                0,
                0,
                1,
                Constant.ROUTE_CONFIRM_BUTTON_DURATION,
                Constant.ROUTE_CARD_TRANSLATION_DURATION,
                Constant.FADE_DURATION));
        setSelectedRoute(route);
        mUtilites.hideKeyBoard(getCurrentFocus(), getBaseContext());
    }

    @Override
    public void updateTransparentLayoutVisibility(int mode) {
        transparentView.setVisibility(mode);
        routeRowLayout.setVisibility(mode);
    }

    @Override
    public void setSelectedRoute(Route route) {
        selectedRoute = route;
        routeNameTextView.setText(route.getName());
        routeDescriptionTextView.setText(route.getDescription());
        routePriceTextView.setText(String.valueOf(route.getPrice() + getString(R.string.EGP)));
    }

    @Override
    public void backAction(boolean animationFlag) {
        if (animationFlag) {
            if (animationPermissionFlag) {
                animationPermissionFlag = false;
                shadowLayout.startAnimation(UiHelper.fadeTranslationAnimation(
                        0,
                        selectedRoute_Y,
                        1,
                        0,
                        0,
                        Constant.ROUTE_CARD_TRANSLATION_DURATION,
                        Constant.FADE_DURATION));

                Animation animation = UiHelper.fadeTranslationAnimation(
                        0,
                        selectedRoute_Y,
                        1,
                        0,
                        Constant.ROUTE_CONFIRM_BUTTON_DURATION,
                        Constant.ROUTE_CARD_TRANSLATION_DURATION,
                        Constant.FADE_DURATION);

                animation.setAnimationListener(new Animation.AnimationListener() {
                    @Override
                    public void onAnimationStart(Animation animation) {

                    }

                    @Override
                    public void onAnimationEnd(Animation animation) {
                        updateTransparentLayoutVisibility(View.GONE);
                        animationPermissionFlag = true;

                    }

                    @Override
                    public void onAnimationRepeat(Animation animation) {

                    }
                });
                routeRowLayout.startAnimation(animation);
            }
        } else {
            updateTransparentLayoutVisibility(View.GONE);
        }
    }

    @Override
    public void onClick(View v) {
        switch (v.getId()) {
            case R.id.transparent_view:
                backAction(true);
                break;
            case R.id.confirm_button:
                routeActivityPresenter.confirmRouteAction();
                break;
        }
    }


}

