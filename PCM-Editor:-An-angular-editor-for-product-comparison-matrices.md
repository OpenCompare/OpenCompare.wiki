PCM Editor
============
### (We're working on this page)

# Welcome

Welcome to the PCMEditor, this project is part of OpenCompare.org and aims to offer a tool for exploiting and editing product comparison matrices.

# Help !

We're always looking for help from contributors, as user by reporting issues or as developers by fixing bug or adding new features.

# Using PCMEditor

PCMEditor has begun as part of OpenCompare project, but it's now a complete independent angular library. To use it, just download PCMEditor.js and PCMEditor.css and add it to your angular project. Now include PCMEditor as a dependency in your app.
```
var app = angular.module('app', ['PCMEditor']);
```

### Dependencies
The editor is based on ui-grid, to learn more about it, go to http://ui-grid.info/

# Developer

If you want to help contributing to PCMEditor, it is advisable to know first how ui-grid is working. 
 
### Project structure

```
    /editor
      /core
        /controllers
          /CommandsCtrl.js
          /CreatorCtrl.js
          /EditorCtrl.js
          /FeatureGroupCtrl.js
          /FiltersCtrl.js
          /GridCtrl.js
          /ShareCtrl.js
          /ToolbarCtrl.js
          /TypesCtrl.js
          /CommandsCtrl.js
        /directives
          /creator.js
          /embeddedEditor.js
          /featureGroup.js
          /toolbar.js
        /services
          /editorOptions.js
          /editorUtil.js
          /expandEditorService.js
          /featureGroupService.js
          /sortFeaturesService.js
          /typeService.js
        /stylesheets
          /editor.css
      /features
        /charts
        /configurator
        /embed
        /importexport
      /templates
```

The project is divided in two part, first the core which contains what's essential. Then features, they are extensions of the PCMEditor, adding features. Each new features should be placed in the "feature" folder, unless explicitly decided.  

### Core

Core contains lot of controllers, in fact there is a main controller, who is acting as an entry point, it's the EditorCtrl. Except for ToolbarCtrl, all are acting like subcontrollers. Because of ui-grid, we can't declare controllers in view, so our only solution is this separation.

### Roadmap

1 - Make an independent project with PCMEditor
2 - Automate minification in one single file (html templates included)
3 - Improve feature groups experience 