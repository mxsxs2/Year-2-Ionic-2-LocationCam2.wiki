The project is fully written in Typescript.

There is 5 main modules/pages:

-albums

  It is responsible to list the pictures from a given library (LocationCam2) using PhotoLibrary plugin.
  This plugin was not ionic native at the time i started the app so i had to acquire a special ionic-native library for it 
  in order to use. This library is now available in ionic-ionic native.
  The module uses Social sharing plugin to share the pictures with other applications.
  To show the picture in bigger view the module opens up the picture module as a modal on top

-camera

 The camera module uses the Camera and PhotoLibrary plugins to take and save the picture. Geolocation plugin is used to get 
 the current position of the device. To get the current location in words not coordinates, the coordinates are sent to 
 Google's maps API.

-picture

 The picture module is reliable to show the pictures when the user clicks on it in the Album page

-settings

 This module shows the settings page it highly relies on the Settings directive and Settings provider

-settings provider

 The provider stores every settings of the application. It is injected into the camera and settings modules
 It uses Storage plugin to store the settings after the application is closed.

-settings directive

 This directive is used to capture the click on every setting toggle and drop down. From OO point of view, this directive 
 is crucial as the settings provider has many different settings. It is easier to change something in the directive, than 
 change every settings item one by one.


-CDVPhotoLibraryPipe

 The pipe is used to sanitize the picture URLs on the Album page
 
 
  