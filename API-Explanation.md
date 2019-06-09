## API Installation

This API requires Gear VR Framework. Please set up GVRFramework to project and then add this project.

Or, reference Code usage page

### Add dependency

```
dependencies {
	...
	implementation 'com.github.GC-RESPECT:RESPTECT:1.0.0'
}
```

## API Methods

| name                                             | description                                         |
| ------------------------------------------------ | --------------------------------------------------- |
| RespectPlayer(GVRActivity activity, String path) | Constructor                                         |
| onResume()                                       | This method must call on activity's onResume state. |
| onPause()                                        | This method must call on activity's onPause state.  |
| setFilePath(String path)                         | Set up new file path.                               |
| setPlayerSpeed(double speed)                     | Set player speed (Default 1.0)                      |

