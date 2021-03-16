Notes on-the-knees for android-libjpeg-turbo project.

compressToJpeg() from YuvImage class has memory leaks until Android 8 at least: https://www.programmersought.com/article/43404368340/

To build android-libjpeg-turbo: install NDK

Start build from source tree with command [path_to_ndk]/ndk-build NDK_PROJECT_PATH=. APP_BUILD_SCRIPT=.\Android.mk APP_PLATFORM=android-21 or run ndk-build from their directory after set paths to source tree.

Copy libraries from libs subdirectory to jniLibs directory in project tree.

Copy Java files from android-libjpeg-turbo\jni\vendor\libjpeg-turbo\libjpeg-turbo-2.0.6\java\org\libjpegturbo\turbojpeg to project tree. 

Example, based on https://github.com/libjpeg-turbo/libjpeg-turbo/issues/161#issuecomment-319248983:
Getting frame from camera (v1 API) preview in YUV NV21 format and compress to JPEG.
<pre>
ByteArrayOutputStream stream = new ByteArrayOutputStream();
TJCompressor tjc = new TJCompressor();
tjc.setSourceImage(new YUVImage(NV21toI420(finalRotatedImage, null, camera1PreviewSize.height, camera1PreviewSize.width), camera1PreviewSize.height, 2, camera1PreviewSize.width, TJ.SAMP_420));
tjc.setJPEGQuality(95);
byte[] jpg_data = tjc.compress(TJ.FLAG_ACCURATEDCT);
int actual_size = tjc.getCompressedSize();
stream.write(jpg_data, 0, actual_size);
tjc.close();
...
stream.reset();
</pre>

Enjoy.

NV21toI420() here: https://gist.github.com/dukess/fcd83c0311567c044934a835a52914ce

