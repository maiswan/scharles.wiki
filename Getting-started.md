## Initial Setup

* Customize configurations

To change the wallpaper pool, open `/server/env.json` and edit the `Private.wallpaper.data.Paths` object:
```json
"Paths": [
	"./assets/123456.webp",
	"./assets/345612.webp",
	"./assets/561234.webp"
]
```

Other default settings are also stored in the file. These defaults are automatically applied to clients who connect to the server.

* Build and run the client
  * `npm run build:client`
  * The built client is at `/dist/index.html`
* Run the server
  * `npm run start:server`

## Changing settings at runtime

You can retrieve and set state through the server CLI or the server HTTP endpoint. For more, refer to [[Modules]].

#### Server CLI
    Syntax:  clientId component action [parameter1 [parameter2...]]
    Example: 2 noise disable

#### HTTP endpoint
    Syntax:  localhost:port/clientId/component/action[/parameter1[/parameters...]]
    Example: localhost:12024/-1/backdropFilter/set/blur 32px