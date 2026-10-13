# Setup

At first, download the latest [KubeJs](https://modrinth.com/mod/kubejs/versions) and [ModernTabs](https://modrinth.com/mod/moderntabs/versions) version.

# Creating and applying a tab design

You can simply create a new JavaScript/js file in the startup_scripts folder. This code can be used as an orientation:

```javascript
// The TabIconBackground class combines any possible state of the tab icon background
// It uses the default vanilla sprite if it doesn't find a sprite in the given location
// the sprites for the icon background has to be located under textures/gui/sprites/creative_inventory/
// the sprite file for the icon background depends on: tab_tabIdentifer_row_column_selectionState.png
// example file name: tab_example_top_left_selected.png
const exampleTabBackgrounds = new TabIconBackground("examplemod", "example"); // example is the tabIdentifier

// in this example the first argument represents the text background color
// the second argument defines the location of the sprite file and the third and fourth defines the rendered width and height of the example_titel.png
// the sprite file has to be in the sprites folder (in this example under: textures/gui/sprites/creative_inventory/example_titel.png)
const spriteTabTitel = new SpriteTabTitel()
                       // the location of the titel sprite
                       .spriteTabTitelLocation("examplemod:container/creative_inventory/example_titel")
                       // the background color
                       .backgroundColor(new ModernColor("#36454F").lighten(0.5))
                       // sprite width
                       .width(64)
                       // sprite height
                       .height(10);

// just an example color
const exampleColor = new ModernColor("#36454F");

// create a new tab design
const tabDesign = new TabDesign()
        // makes it possible for the defined creative tab to use custom sections
        .sectionsEnabled(true)
        // changes the tab icon background sprite in any given state
        .tabIconBackground(exampleTabBackgrounds)
        // displays a sprite instance of an regular Minecraft item.
        // the sprite for the custom icon has to be located under textures/gui/sprites/
        .tabIconLocation("examplemod:example_icon")
        // changes the sprite for the scrollbar
        // the scrollbar for the custom icon has to be located under textures/gui/sprites/
        .tabScrollerLocation("examplemod:example_scroller")
        // modifies your creative tab titel
        // options: 1) aura text style (equivalent to the text of the creative tab banners)
        //          2) sprite (uses a sprite as your creative tab titel)
        //          3) custom (uses the default vanilla style text rendering, but with more configuration options like the text color)
        .customTabTitel(spriteTabTitel)
        // sets only the creative tab background texture color and the scrollbar texture color
        .backgroundColor(exampleColor)
        // this method combines the backgroundColor method and the tabIconBackground method, so you can color the whole tab in a single method call
        .color(exampleColor);

// use your already registered creative tab (in this example: EXAMPLE_TAB)
ModernTabs.configureTab("examplemod:example_tab", tabDesign);

// this defines which items are included in which section
// for creating a section you need to define a json file in your assets folder (scroll down a little, if you want to know how create a section)
SectionedItems.addItem("examplemod:example_section", "examplemod:example_item");
```