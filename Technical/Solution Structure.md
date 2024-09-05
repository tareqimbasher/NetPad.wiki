This document aims to provide an overview of the solution, high-level concepts and how things are wired up.

## The Solution

The solution is mainly divided into the following projects:

![Solution Screenshot](image2.png)

### `Apps`

This solution folder contains applications (executables).

#### `NetPad.Apps.App`

This is the GUI app. It includes an ASP.NET backend and a JavaScript SPA, built with [Aurelia 2](https://docs.aurelia.io/), for the UI.

The ASP.NET backend does most of the heavy lifting like session management, executing scripts, scaffolding database connections...etc. It also serves the SPA web app which is rendered within a "shell." The backend is instructed on which shell should be used at startup. There are currently 3 shells the SPA can be rendered through.

- **Web Browser:** Browsing to the app once the backend is running will serve the SPA directly in the browser.
- **Electron:** When the ASP.NET backend starts, it will create the main Electron window which in turn loads the SPA using the same URL the web browser shell uses. Essentially the Electron window is acting as a portable browser.
- **Tauri** `WIP`**:** This is in the testing phase still. [Tauri](https://v2.tauri.app/) is a native shell written in Rust that creates a window with a WebView control. In this case, the Tauri app starts first, before the ASP.NET backend. When launched it starts the backend and then loads the SPA, via the same URL as the other shells, into its WebView control. Tauri is a much more lightweight shell than Electron. You can read more about it [here](https://github.com/tareqimbasher/NetPad/issues/237).

#### `NetPad.Apps.Shells.Web`

This project contains services specific to the Web (Browser) shell. These services are needed for the ASP.NET backend to communicate with the SPA running in the web browser. Communication from the backend to the SPA is needed for things like opening new windows, asking user for input...etc.

#### `NetPad.Apps.Shells.Electron`

This project contains services specific to the Electrons shell. Like the previous project, it contains services for the ASP.NET backend to communicate with the SPA hosted in Electron windows. When the ASP.NET backend starts, and is instructed to use the Electron shell, it creates the main Electron window using services implemented in this project.

This project has a reference to [Electron.NET](https://github.com/ElectronNET/Electron.NET) which provides the ability to call into Electron.js from .NET code.


#### `NetPad.Apps.Shells.Tauri`

Placeholder (`WIP`)

#### `NetPad.Apps.Shells.Common`

As the name suggests, this project contains code that all other shells, and the main ASP.NET app depend on. Some notable components included in this project:

- Interfaces that are implemented by each shell project discussed previously
- Implementations for some interfaces defined in `NetPad.Runtime` (the project with most of the core functionality) like an implementation of the `ISettingsRepository`
- All the Commands/Queries (use cases) the application handles

### `Core`

This solution folder contains "core" projects that do not depend on other projects in the solution but each other. They are meant to be as standalone as possible and should be able to be used in apps outside the NetPad ecosystem if needed.

There is currently only 1 project in this folder, although in the not so distant past there were many more 😄

#### `NetPad.Runtime`

This is the main core library that contains most of NetPad's functionality.

### `External`

This solution folder contains projects that were developed for use in NetPad but the intention is to separate them into their own repositories and published as NuGet packages. They will eventually be external dependencies that NetPad depends on.

#### `O2Html`

This library serializes .NET objects and values to HTML text and is what powers the `Dump()` method when executing scripts within the NetPad GUI. Dumped objects and values are serialized to HTML and rendered in the Output pane within NetPad.

#### `OmniSharp.NET`

This library is used to start and interact with an OmniSharp server instance. OmniSharp has little to no documentation and it was a real challenge figuring out how to get it to work. It provides an easy to use interface and abstracts the complexity of starting and interacting with OmniSharp.

### `Plugins`

This solution folder contains plugins for NetPad. The current Plugin system is quite sparse but will be improved.

#### `NetPad.Plugins.OmniSharp`

Contains NetPad specific functionality provided by OmniSharp.







<!-- 
- `Apps`: Contains client (frontend) apps
  - `NetPad.Apps.App`: This is the GUI app. It includes an ASP.NET backend that does most of the heavy lifting. The front end is  .NET Web App that enables interacting with NetPad's backend over HTTP and WebSockets. It offers an Electron and a browser web interface.
- `Core`: The "NetPad Backend". These libraries are meant to represent the core of NetPad's functionality. They have minimal dependencies on external packages, and don't have any dependencies to any other libraries outside of the `Core` folder. They are meant to be shared across different client apps.
  - `NetPad.Domain`: This contains the core domain model of NetPad. This has no dependencies on any other libraries through-out the solution. This library is meant to hold the bare minimum that can represent a NetPad application.
  - `NetPad.Application`: this contains higher level abstractions that call into `NetPad.Domain` to do things. This is the main entry point for a client application to interact with the NetPad backend.
  - `NetPad.Compilation`: this contains code centered around the parsing and compilation of code. "Code" can potentially mean more things than just "C#". Which is why it was structured in a way where more languages can be interoduced later.
  - `NetPad.Presentation`: this contains code that is responsible for representing script output in a number of different formats. For example, `NetPad.Apps.App` will want to represent script output as HTML to render it to users in the Electron/Web interface, so it would use an `HtmlPresenter` included in this library. Others might want to use a `TextPresenter`.
  - `ScriptRuntimes`
    - `NetPad.ExternalProcessScriptRuntime`:this is an implementation of a `IScriptRuntime` that uses the method of running a user's script as an external, standalone, process.
    - `NetPad.ExternalProcessScriptRuntime.Interface`: this is an abstraction of shared code that is needed by both the `NetPad.ExternalProcessScriptRuntime` library and the user's compiled assebly that's running that will reference this library.
    - `NetPad.InMemoryScriptRuntime`: this is another implementation of a `IScriptRuntime` that uses the method of running a user's script entirely in memory. *(NetPad does not use this implemenetation anymore)*




The general idea is to keep session and most of the control in the .NET backend. Even if the frontend client changes,
retaining all the control on the backend gives us the ability to switch to a full native UI later on without having to
recode all the application layer -->