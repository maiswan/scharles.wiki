scharles is a modular software where it's easy to add or remove additional features. The entire client is made of modules. There are two ways to control the modules.

#### Server CLI
    Syntax:  clientId component action [parameter1 [parameter2...]]
    Example: 2 noise disable
#### Server HTTP endpoint
    Syntax:  localhost:port/clientId/component/action[/parameter1[/parameters...]]
    Example: localhost:12024/-1/backdropFilter/set/blur 32px


## General Module Features
All modules expose these features:
| Feature | Description |
|---------|-------------|
| `enable()` | Enable the module |
| `disable()` | Disable the module |
| `toggle()` | Toggle the module |
| `isEnabled()` | Retrieve whether the module is enabled |
| `set(key: string, value: unknown)` | Provide additional data for the module |
| `get(key: string) ⇒ unknown` | Retrieve data from the module |
| `enableDebug()` | Enable debug mode |
| `disableDebug()` | Disable debug mode |
| `toggleDebug()` | Toggle debug mode |
| `isDebugging()` | Retrieve whether the module is in debug mode |

The behavior of debug mode varies between modules, but for built-in modules, debug mode displays an overlay which shows the module's important state data.

## Built-in Modules
* [[BackdropFilter]]
* [[Noise]]
* [[Ripple]]
* [[Self]]
* [[Wallpaper]]

## Do-it-Yourself

The page [[DIY Module]] contains a simple guide to get started.