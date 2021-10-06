BepInEx NuGetUpload service allows modding communities to upload and maintain publicised and stripped game assemblies on [BepInEx NuGet feed](https://nuget.bepinex.dev/).

The service is intended for Unity game modding communities to generate and distribute game-specific assemblies easily.  
Basic information:

* Service URL: <https://nuget-upload.bepinex.dev/>
* The service is maintained by the [BepInEx organization](https://bepinex.dev/)
* We only store publicised and stripped game assemblies. In other words, we only provide means to distribute games' publically available API definitions. **We do not store or manage original game assemblies.**
* In case of issues or questions, feel free to [join our Discord server](https://discord.gg/MpFEDAg).

## How to upload game assemblies

> This guide is intended for modders who want to upload game-specific assemblies to [BepInEx NuGet feed](https://nuget.bepinex.dev/).  
> If you are an end-user who wants to consume packages, refer to [how to include packages into your project](#how-to-download-game-assembly-packages).

Do the following:

1. Obtain the upload key.

    To upload game assemblies, you'll first need an upload key. To obtain one, [fill out and send a key request form](https://github.com/BepInEx/BepInEx.NuGetUpload.Service/issues/new?template=key_request.yaml).

    **NOTE:** The upload key is multi-use and is valid for as long as you actively maintain the package. Keep the key secured, but feel free to share it with other modding community members who are willing to help with maintaining the package.

    If the key is lost or compromised, feel free to resubmit the form with a request to reset the key.

2. Go to <https://nuget-upload.bepinex.dev/>

   Once the page is loaded, you should see the following form:

    ![](https://i.imgur.com/hUazTNF.png)

3. Enter your upload key.

    If entered correctly, you will not see any errors:

    ![](https://i.imgur.com/OEtQgKq.png)

4. Enter the game version for which you'll upload the assembly.

    Allowed format is `X.Y.Z.W` where `W` is optional. 

    ![](https://i.imgur.com/XSBbxZ0.png)

4. Select assemblies to upload.

    Click `Choose files` and select all assemblies that you will want to include in the package.

    **NOTE:** Make sure the assemblies are original game assemblies that are **not** publicised and **not** stripped. The assemblies will be automatically stripped and publicised before they are pushed to NuGet.

    ![](https://i.imgur.com/I66GCsU.png)

5. Click `Upload`.

    If everything is correct, the `Upload` button will become clickable. Clicking on will begin the upload process. If any errors occur, you will be notified of them.

6. View the resulting package.

    If upload was successful, you will be prompted to view the uploaded package:

    ![](https://i.imgur.com/BlWgck4.png)

## How to download game assembly packages

In order to use the package from <https://nuget.bepinex.dev/>, you will need to configure NuGet to add it as an additional source.

> Note: Alternatively, use [BepInEx.Templates](https://docs.bepinex.dev/articles/dev_guide/plugin_tutorial/1_setup.html#installing-bepinex-plugin-templates) template pack which includes BepInEx plugin templates with preconfigured NuGet settings.

For C# projects, do the following:

1. Create `NuGet.Config` in your solution folder.

    Add the following contents (or edit your existing file to include the new source):

    ```xml
    <?xml version="1.0" encoding="utf-8"?>
    <configuration>
      <packageSources>
        <add key="BepInEx" value="https://nuget.bepinex.dev/v3/index.json" />
      </packageSources>
    </configuration>
    ``` 

2. Add package references normally.

    Use your IDE to add the packages normally. You should be able to search for all packages available on [BepInEx NuGet feed](https://nuget.bepinex.dev/)

    **NOTE**: NuGet package versions will be of format `X.Y.Z.W-r.N` where `N` is automatically incremented by the uploader service.  
    If you need to target the latest available game libraries, use wildcard `*-*` instead of `*`.

3. Enable `Allow unsafe code` in your project

    This is needed so that your code can access private members at runtime.

    If you use new `csproj` format, you can simply add `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>` to `PropertyGroup` element.