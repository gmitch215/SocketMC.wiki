SocketMC automatically creates experimental versions on each push. You can view how to use them below.

> [!NOTE]
> Mods are **backwards compatible** with their plugin counterparts, meaning that **newer** mod versions can work with **older** plugin libraries. They also do not need to be on the same Minecraft version.

## [Jenkins](https://ci.codemc.io/job/gmitch215/job/SocketMC/)

Builds published to the `master` by the commit are available on the [Jenkins Pipeline](https://ci.codemc.io/job/gmitch215/job/SocketMC/). This is usually the primary download source for hotfixes, and not versions that are currently in development.

## GitHub Packages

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

## GitHub Actions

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

## Building from Source

You can build SocketMC from your own source.

### Prerequisites

- [Git](https://git-scm.com)
- [Java 21](https://adoptium.net)

### Setup

1. Open your computer terminal.

2. Run the following commands:

```bash
git clone https://github.com/gmitch215/SocketMC
cd SocketMC
```

3. Select the specified commit / branch to use.

```bash
# Selects the 'ver/1.21-0.3.1' development branch
git checkout ver/1.21-0.3.1 

# Selects the '279fdb9' commit
git checkout 279fdb9
```

4. Build the project.

```bash
# On Windows
gradlew build

# On Linux/macOS
./gradlew build
```

5. Wait for the project to finish building.
6. Your mod files are located in the `mod/{flavor}/build/libs` folder, and named `socketmc-{version}.jar`.