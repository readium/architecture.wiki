Welcome to the readium-2 wiki!

#Work plan for the Readium-2 project

Initially, the WG was targeting a project in three main phases:

- The definition of a global architecture for the new SDK, plus a target budget and planning for the development;
- The definition of the API to be used by the Reading Systems using SDK;
- Parallel development of different implementations in native code for iOS, Android devices, JAvascript (or Typescript) for Web readers and hybrid desktop applications, Golang for a server side Web application.

This plan was change late-2016, and we chose another path: 
- focusing on the EPUB 3 parsing side first, creating what we call a "streamer", i.e. a software that parses EPUB files and exposes a JSON manifest plus all publications resources via http;
- implement a prototype in Golang, then in Swift, refine the architecture and API using these prototypes;
- then focus on the rendering part, defining its architecture and implementing it in different languages for different environments.  

#Others
[[Documents and Communication]]

