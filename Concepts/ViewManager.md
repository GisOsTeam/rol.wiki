# Rol View Manager

[RTFM](https://mermaid-js.github.io/mermaid/#/classDiagram)

```mermaid
    classDiagram
    class ViewManager
    ViewManager: - Extent currentExtent
    ViewManager: - Extent[] pastExtends
    ViewManager: - Extent[] futureExtends
    ViewManager : +fitToLastView()
    ViewManager : +fitToNextView()
    ViewManager : +fitToInitialView()
    ViewManager : -olMap.on('moveend', updateState)
        
    RolContext *-- ViewManager
    
        
    class useViewManager
    useViewManager : +fitToLastView
    useViewManager : +fitToNextView
    useViewManager : +fitToInitialView
    
    RolContext <.. useViewManager
    Hook <|.. useViewManager
    useViewManager <.. ButtonPreviousView : fitToLastView 
    useViewManager <.. ButtonNextView : fitToNextView
    useViewManager <.. ButtonInitialView : fitToInitialView
    
    ButtonPreviousView <|-- BaseButtonTool
    ButtonNextView <|-- BaseButtonTool
    ButtonInitialView <|-- BaseButtonTool
    
```
