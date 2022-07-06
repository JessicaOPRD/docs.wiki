## Defining a new style from an existing default basemap

I had a really hard time re-discovering how to do this in July 2022. I would not be surprised if this changes in the future.

1. Go to [arcgis.com](https://www.arcgis.com/) and sign in
2. Click "Map" in the top nav to create a new map
3. Click "Switch to Map Viewer Classic"
4. Click the "Basemap" tab to select a starting basemap
5. Click the "Content" tab
6. Click the "[Basemap] Canvas" item to open its layers — there should be two, a "Reference" which includes content like labels and a "Base" which includes feature colors — in January 2022 I feel like this was only one layer where all styles could be edited
7. Hover over one of the layers
8. Click the "Change Style" icon 🟡🟥 to open the style editor — you will be asked to first "Save style as" before initiating edits on either layer

I tried to use the style JSON export/import between ArcGIS accounts, but I could not get this feature to work. I also think it's odd that I could only figure out how to edit styles in the "Classic" tool. [This tutorial](https://www.esri.com/arcgis-blog/products/arcgis-online/mapping/make-your-own-map-style/) from Esri indicates it's necessary right now.

To view all style layers created via the online editor, click "Content" in the top nav.