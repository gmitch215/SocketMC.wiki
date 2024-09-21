SocketMC automatically creates experimental versions on each push. You can view how to use them below.

## For Users (Mod Only)

### [Jenkins](https://ci.codemc.io/job/gmitch215/job/SocketMC/)

Builds published to the `master` by the commit are available on the [Jenkins Pipeline](https://ci.codemc.io/job/gmitch215/job/SocketMC/). This is usually the primary download source for hotfixes, and not versions that are currently in development.

### GitHub Packages

You can download mod files without logging in by the commit using GitHub Packages.

1. Navigate to the [GitHub Packages](https://github.com/gmitch215/SocketMC/packages/) page.
2. Click on your runtime flavor based on its suffix name.
  - For example, the Fabric flavor is named `xyz.gmitch215.socketmc.socketmc-fabric`.
  - The NeoForge flavor is named `xyz.gmitch215.socketmc.socketmc-neoforge`.

![image](https://github.com/user-attachments/assets/19a525ea-fea0-4369-bef0-c29f10a50f40)

3. On the right side should be a section named `Assets` with a long list of files to download.
4. Click on the asset that only ends in `.jar` (it is usually the last one)

![image](https://github.com/user-attachments/assets/8028eb1f-ab37-4879-81cd-faf906554226)

The file you have downloaded should be your mod jar.

### GitHub Actions

> [!NOTE]
> This requires you to be logged in to a GitHub Account.

The GitHub Actions CI automatically builds experimental versions by the commit.

1. Navigate to the [GitHub Actions](https://github.com/gmitch215/SocketMC/actions/workflows/build.yml) page.
![image](https://github.com/user-attachments/assets/dfcebee3-2d27-41cf-aaaa-b764910e7ef3)

2. Click on your specified experimental build (usually this will be provided).
3. Click on the `socketmc` artifact name to download the full build.
![image](https://github.com/user-attachments/assets/57d51ca5-dd0b-4776-9b24-04cbb2817391)

4. Unzip the `socketmc.zip` folder.

Your mod jar is located in the `mod` -> `{platform}` -> `build` -> `libs` folder.

For example, the fabric mod is located in `mod/fabric/build/libs` folder.
![image](https://github.com/user-attachments/assets/8de127ab-8bdb-443f-92aa-bd614b33abce)



## For Developers

Builds are published on [GitHub Packages](https://github.com/gmitch215/SocketMC/packages/) by the commit. They are used in the same version format, except that the GitHub commit hash is now apart of the version string.

For example:

```xml
<dependency>
  <groupId>xyz.gmitch215.socketmc</groupId>
  <artifactId>socketmc-core</artifactId>
  <version>1.21-0.3.0-b801a6d</version>
</dependency>
```