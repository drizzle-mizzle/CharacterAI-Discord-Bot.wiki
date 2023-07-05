# Run
1. Install [.NET 7 Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/7.0) (not SDK, you won't need it)
2. Go to the project directory<br>
  ![image](https://github.com/drizzle-mizzle/CharacterAI-Discord-Bot/assets/55811932/5f57cb57-2cb4-465c-9e14-dd7a157639f2)
3. Execute `dotnet run`

# Complie
1. Install [.NET 7 SDK](https://dotnet.microsoft.com/en-us/download)
2. Clone the repo
3. Go to the project directory<br>
4. Execute `dotnet publish -c Release -r win-x64 --self-contained true`<br>
  If you use Linux or macOS, change `win-x64` to `linux-x64` or `osx-x64` accordingly;<br>
  If you use 32bit system, you can change `-x64` to `-x86`, but I can't guarantee it will work, you're on your own here<br><br>
  ![image](https://github.com/drizzle-mizzle/CharacterAI-Discord-Bot/assets/55811932/fc439b1b-0984-463f-b72b-f3b9b330ab01)<br>
5. Go to the `CharacterAI-Discord-Bot\bin\Release\net7.0\[win|linux|osx]-x64`
6. Your built application will lay **in the `publish` folder** ready to work.

#

- If you publish for the Windows, you may want to add `-p:PublishSingleFile=true` parameter to the publish command, so you could get a pretty little .exe file instead of the .dll mess:

```powershell
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true
```
- But you will have to manually copy the `Config.json` file with `img` and `storage` folders from `[win|linux|osx]-x64` folder to the `publish` folder.

  ![image](https://github.com/drizzle-mizzle/CharacterAI-Discord-Bot/assets/55811932/171bb328-d208-48f1-975b-8212683e065c)
  ![image](https://github.com/drizzle-mizzle/CharacterAI-Discord-Bot/assets/55811932/a9c9d674-30b6-4dec-bd68-214fe14d2fea)
