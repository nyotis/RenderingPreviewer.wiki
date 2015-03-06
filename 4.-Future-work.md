1. Disabled Ping/Pong control for the Release fork ( data->client->write("PINGPONGCONTROL 0 "); )    
2. Kept codebase tidy by forking two versions (Debug, Release). Support is almost complete. Scons debug flag 'debug=1' gets activated with #ifdef _DEBUG. (Alternative -> http://coan2.sourceforge.net/index.php?page=about)    
3. Support for single EXR export
4. Synchronize the Source and Stack layers, so that the artist can draw a layer in-between the bakground and foreground without the need to manually re-arrange order.   
5. Hook FeedbackLooper with the BB_RV_Driver.    
6. Refactor/Optimize BB_RV_Driver   
Improve naive implementations without sacrificing simplicity. Specifically:  
* Use a single 'write' function based on a template, see end of doc.     
* Overload for multiple reads.  
* Perhaps the newImageSource() and newImageSourcePixels() calls should be put together.   
In order for RV to create space for the image, the newImageSource() function needs to be called. Once this is done, the pixel blocks refer to the Media Name. The Media Name identifies where the pixels will go. newImageSource() returns the name of the new source, but we'll only need that to setup the source pixels _not_ to send the tiles. In order to achieve that, a Mu lexical block needs to be made that calls the two newImageSourcePixels() calls with the output from newImageSource(). 
The final string should be like this:

      {
        let s = newImageSource(...);     
        newImageSourcePixels(s, ...);    
        newImageSourcePixels(s, ...);    
      }
4. Test with a modern gcc, say 4.8.
5. Apply Clang's static code analysis
6. C++11 support: replace NULL with safer nullptr, substitute 'new' with built-in std::shared_ptr. Do not introduce Boost dependency for this, typedef boost::shared_ptr<std::string> string_ptr;   
7. Recommend areas that should be rendered sooner.    
8. ROI Render functionality nee ds to support Wacom tablets.

=---- Challenges ----=     
1. Explore asunchronous per-bucket communcation. Fix existing, but buggy multi-threading mechanism, explore option for caching into system memory (set-up RV preferences).    
2. RV Image Package can provide correction for correct pixel aspect ratio (anamorphic, spherical).