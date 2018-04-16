1. Search for the `version` word and update accordingly.
2. Make a fresh build.
3. Follow the [Build docs](https://github.com/mozilla/unity-webvr-export/blob/master/docs/build.md) to build the package. This creates the [`WebVR-Assets.unitypackage` file](https://github.com/mozilla/unity-webvr-export/blob/master/WebVR-Assets.unitypackage).
**Important**: When exporting, ensure you are packaging _all_ the items in the folders `WebGLTemplates` and `WebVR`. For some reason, Unity usually unchecks some of the files.
4. Tag with the new version (`git tag vX.X.X`).
5. Push to GitHub (`git push --tags`).
5. Find the tag on the [Releases page](https://github.com/mozilla/unity-webvr-export/releases), updating it with the release notes.

Next, publish the package in the [Unity Asset Store](https://unity3d.com/asset-store/). (Read [Unity's instructions](https://unity3d.com/asset-store/sell-assets) for details.)
1. [Log in](https://publisher.assetstore.unity3d.com/packages.html) with your account tied to the [_WebVR Assets_ package](https://assetstore.unity.com/packages/templates/systems/webvr-assets-109152). (If you do not have access, reach out to `@cvan` on [Slack](https://webvr.slack.com/messages/)).
2. You need to create a draft.
3. Tag with the new version and update all the metadata and related texts.

    ![screenshot](https://user-images.githubusercontent.com/203725/38753520-a4b1b42c-3f2c-11e8-8187-9bc90a2eb7db.png)
4. Open the project in Unity.
5. If you have not already, download and install Unity's official package, [_Asset Store Tools_](https://assetstore.unity.com/packages/slug/asset-store-tools-115) to prepare the package.
6. There will be a menu at the top of Unity's window: `Asset Store Tools > Package Upload`.
7. A modal window will appear, `Please Select Main Assets`.
    **Note**: if you have problems packaging because Unity complains of some extensions, remove the blender files (these are usually the extensions causing the failure) and pack again. Don't forget to restore the files after packaging.
8. Ensure you select every file (except the `.blend` files) in the `Assets > WebGLTemplates` and `Assets > WebVR`.
9. Under `Upload package`, and click the `Upload` button.
