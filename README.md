# mvc_demo

ASP.NET MVC 5 photo-sharing application. It provides CRUD pages for photos with uploaded image data, comments attached to photos, and the standard ASP.NET Identity account and management pages.

## What it does

- `PhotosController` performs Entity Framework CRUD over `Photo`: list, details, create, edit and delete. Uploaded images are stored in the `PhotoFile` byte array with an `ImageMimeType`; records also carry `Title`, `Description`, `CreatedDate` and `UserName`.
- `Comment` stores a subject and body linked to a `PhotoID`. The `Photo` model exposes a `Comments` navigation collection.
- `photoDBContext` maps `Photos` and `Comments` using the connection string `PhotoConnection`; `photoShareContext` maps the same sets using `DefaultConnection`.
- `photoInit` is a `DropCreateDatabaseAlways<photoShareContext>` initializer that seeds three photos and three comments. It is installed in `Global.asax.cs` with `Database.SetInitializer(new photoInit())`.
- `AccountController` and `ManageController` provide the standard ASP.NET Identity registration, login, password and external-login flows.
- Razor views cover Home, Account, Manage, Photos and shared layouts.

## Layout

- `mvc_demo.csproj` - MVC project file. There is no solution file in the repository.
- `Controllers/` - Home, Photos, Account and Manage controllers.
- `Models/` - `Photo`, `Comment`, the two DbContexts, the seed initializer and Identity models.
- `App_Start/` - routing, filters, bundles, Identity configuration and OWIN startup.
- `Views/` - Razor views for all controllers.
- `App_Data/` - SQL Server database files `PhotoConnection.mdf` and its log.
- `Images/` - `flower.JPG`, `orchard.JPG` and `path.JPG`.
- `packages.config` - 37 NuGet packages, including MVC 5.2.3, Entity Framework 6.1.3, ASP.NET Identity 2.2.1, OWIN 3.0.1 and Application Insights 2.2.0.

## Requirements

- Windows with .NET Framework 4.5.2.
- Visual Studio 2017 or MSBuild with NuGet restore.
- SQL Server for `DefaultConnection`. `photoDBContext` expects a `PhotoConnection` connection string, which is not defined in the committed `Web.config`.
- NuGet packages from `packages.config`.

## Build / Run

Open `mvc_demo.csproj` in Visual Studio, restore NuGet packages, build and run with IIS Express. No solution file or command-line build script is included. The database initializer is registered at startup and is configured to recreate its database on every run.

## Tests

No test project or test files are included.

## Status / Notes

`Web.config` commits a plaintext Azure SQL connection string containing a user ID and password; the value should be removed from history and rotated. The seed initializer uses `photoShareContext` while `PhotosController` uses `photoDBContext`, and it references `HumbackWhale.jpg` and `SeaTurtle.jpg`, which are not present under `Images/` (the directory contains `flower.JPG`, `orchard.JPG` and `path.JPG`). Seeding therefore depends on a case-insensitive file system for the flower image and will fail on the missing files. The last commit is 2017-03-06 ("init commit"). No license file is present.
