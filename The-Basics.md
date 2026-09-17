## Opening the paint tool

The paint tool is a designator in every architect menu, next to cancel and deconstruct. It is easiest to find under **Orders**, at the end of the row.

![Paint Tool in the Orders menu](images/architect-orders.png)

You can also bind a key to it: Options > Keyboard configuration, then scroll to the **Dubs Paint Shop** section at the bottom.

![Painting tool keybinding](images/keybinding.png)

The tool icon can also be shown on the main button bar (see Options below).

## The paint window

![The paint window](images/paint-window.png)

From top to bottom:

- The current palette. Click a swatch to make it the current colour.
- **Current** shows the colour you are painting with, with hex and R/G/B boxes you can type into. Copy and paste works in the hex box.
- **Palettes** lists every saved palette. The star marks favourites, which sort to the top. The cog opens the palette menu.
- The colour picker: hue bar on the left, saturation and brightness on the right.
- **Tools**, top row: paint tool (paints anything), paint terrain, paint walls, paint doors, paint buildings, paint apparel.
- **Tools**, bottom row: eraser (strip paint from things), erase terrain, colour zone, object eyedropper, pixel eyedropper, cancel paint designations.

Drag the window by its title bar; it remembers where you left it.

## Painting

Pick a colour, pick a tool, then click or drag over the map. Painting a building tints it using the same mask its stuff colour uses, so anything that can be made from stuff or that has a colour of its own can be painted. Buildings without a colour mask will not tint, and the tool leaves them alone.

- **Bed sheets**: hold left Ctrl while painting a bed to tint the sheets instead of the frame. This needs the "Tint bed sheets" option on.
- **Apparel**: use the apparel tool on clothing lying on the map, or in instant mode on a pawn to recolour everything they are wearing.
- **Terrain**: the terrain tool paints constructed floors and carpet. Painted floors survive being moved on a gravship.
- **Zones**: the colour zone tool recolours a zone's overlay.

## Job based painting

By default painting is a job, like vanilla painting:

1. You designate things or floors with the tool. They get a paint marker in the colour you chose.
2. A colonist with the **Art** work type enabled fetches **dye** from a stockpile and paints them. Dye is made from tinctoria, the same as vanilla paint.
3. You can also right-click a designated thing with a colonist selected and force the job.

If nobody is painting, check that you have dye, that it is not forbidden, and that someone has Art enabled. The cancel paint designator (last tool in the bottom row) removes paint markers.

Turn **Job based painting** off in the options to paint instantly with no dye or colonist involved. Instant mode is handy for building in god mode and as a modding tool.

## Palettes

The cog next to a palette opens its menu.

![Palette menu](images/palette-menu.png)

- **Copy Palette** makes a new palette from this one, which is the way to make a new palette: copy one, then edit the copy.
- **Edit Palette** puts the palette into edit mode. A highlight shows which swatch you are editing; click a swatch to select it, then pick a colour and it is written into that swatch.
- **Delete Palette** removes it (you always keep at least one).

While editing, the cog turns into a tick. Click the tick to save and finish.

![Editing a palette](images/palette-edit.png)

Palettes are saved with the mod settings, so they are available in every game.

## Eyedroppers

The **object eyedropper** picks the colour from a thing on the map. It only works on things that store a colour in one of the usual ways (a colour comp, stuff colour, or a graphic colour); anything else is ignored.

The **pixel eyedropper** samples whatever is drawn under the cursor, so it works on anything but may pick up tinting from sunlight, lamps and other effects.

## Options

Click the cog in the window's title bar.

![Options](images/settings.png)

- **Tint bed sheets (Hold Ctrl to paint)**: allow bed sheets to be tinted separately from the frame.
- **Job based painting**: on for colonists to paint with dye, off for instant painting.
- **Limit paint tool to orders**: only show the paint tool in the Orders menu instead of every architect menu.
- **Show paint tool icon on main buttons**: add a button for the paint window to the bar at the bottom of the screen.
