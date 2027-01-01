# 3D Energy House by Lutarym

**English** · [Deutsch](README.de.md) · [Français](README.fr.md) · [日本語](README.ja.md)

![Preview of the card with sample data](docs/preview.png)

Rotatable 3D view of a detached house for Home Assistant, with floors, roof shape, room temperatures, humidity, outdoor temperature, temperature variation, history, open windows, position of the sun, energy flow, garden and a sky that follows the time of day.

The interface is available in German, English, French and Japanese and follows the language set in Home Assistant.

## Features

- 1 to 5 floors, freely named, can be hidden individually
- Four roof shapes: flat, gable, hip and mono-pitch roof
- Floor plan image as a template, rooms are drawn on it with the mouse
- Extensions outside the main building, such as a carport or conservatory
- Room types freely selectable, with suggestions and your own colour
- Temperature, humidity, both or variation as the displayed value
- Outdoor temperature in the info panel and as a board in front of the house
- Labels lie flat on the room floor and turn with the house
- History with slider and play button
- Five styles, switchable in the menu: dollhouse, thermal image, hologram, columns and classic
- Floors move apart and together at the push of a button, finer with a slider
- Sky by time of day with drifting clouds, sunset glow and stars
- Warm light at night in the rooms and in front of the outer walls
- Garden with lawn, hedge and trees, path to the hallway and driveway to the carport
- Open windows and doors mark the room
- North arrow, light according to the position of the sun, and a moon with its phase matching the time
- Energy flow: PV modules on the roof, heat pump and wallbox with live values
- The house is centred automatically and can be moved at any time
- Fold-out menu on the left, closed by default
- Menu settings stay saved for your user, on all devices
- The card uses the full visible height, in the panel view the whole area
- Complete visual editor with a large full-screen room editor

## Installation via HACS

1. Open HACS
2. Custom repositories
3. Enter the repository URL, category: Dashboard
4. Install
5. Reload the browser

## Manual installation

1. Copy `house-3d-card.js` and `three.module.min.js` to `/config/www/`
2. In the dashboard resources add `/local/house-3d-card.js` with the type JavaScript module
3. Reload Home Assistant in the browser

Important: include the card in one way only. If it is additionally listed under `extra_module_url` in `configuration.yaml`, the version loaded first stays active. The card reports this in the browser console with both version numbers. The running version is shown at the top of the editor.

## Operation

| Action | Effect |
|---|---|
| Menu at the top left | unfold view, values, legend and room list |
| Drag with the left mouse button or one finger | rotate |
| Drag with the right mouse button | move |
| Shift and drag | move |
| Two fingers | zoom and move |
| Move button | dragging moves instead of rotating, handy on a tablet |
| Mouse wheel | zoom, after clicking into the image |
| Ctrl and mouse wheel | zoom, at any time |
| Arrow buttons | rotate step by step |
| Auto | continuous rotation on and off |
| Centre | centre the house again |
| Click on a room | select the room, details on the right |
| Slider at the bottom | transparency |
| Floors | moves the floors apart and together again |
| Spread floors in the menu | lifts floors and roof continuously |
| Style in the menu | changes the style |

The mouse wheel only zooms after a click into the image. Otherwise scrolling the page would get stuck on the card as soon as the pointer is over it.

As long as you have neither moved nor zoomed, the house is centred again with every change of size. Extensions, the outdoor temperature board, the north arrow and the devices and labels of the energy flow are taken into account. The garden is not.

## Displayed values

| Values | Colouring | Label |
|---|---|---|
| Temp | by temperature | degrees |
| Humidity | by humidity | percent |
| Both | by temperature | both values |
| Variation | by range | range in kelvin |

In the editor you set which display applies as long as you have chosen nothing in the menu. It can be switched in the menu at any time, and the choice stays saved.

## Settings in the menu

The card remembers what you set in the menu for your Home Assistant user: style, values, the switches under View, “Spread floors” and the transparency. The next time you open it everything is as before, also on another device with the same user. The card does not remember rotation and zoom.

- If you change “Style when opened” or “Values when opened” in the editor, or `opacity` in YAML, the setting from the editor applies again.
- Cards with the same title share the settings.
- In the preview of the card editor the card shows the configuration. There, and in the edit mode of the dashboard, it saves nothing.

## Outdoor temperature

In the editor, enter a sensor or a weather entity under Outdoor temperature. The value appears at the top of the info panel and as a flat board in front of the house, coloured by the temperature scale. The board can be hidden separately in the menu.

For `weather` entities the attribute `temperature` is used. Weather entities keep no long-term statistics, so the outdoor temperature stays empty in the history. With a sensor with `state_class: measurement` the history works too.

## Variation

Shows for each room how much the temperature varied in the chosen period: the range between the lowest and the highest value. The default is 24 hours, adjustable in the editor, 0 switches the function off.

It is based on the hourly minimum and maximum values of the long-term statistics plus the current reading. In the history, the time window before the selected point in time applies.

| Range | Colour |
|---|---|
| up to 1 K | green, stable |
| 1 to 2 K | light green |
| 2 to 3 K | yellow |
| 3 to 4 K | orange |
| above 4 K | red, unsteady |

These steps are a choice made for this card, not a standard.

## History

If you enter a period in hours in the editor, a bar with slider, play button, time and the button Now appears at the bottom. The house then shows the values of the selected point in time.

Reference values: 24 is a day, 168 a week, 720 a month, 8760 a year. One playback takes about 30 seconds at most; for long periods hours are skipped to achieve this.

It is based on the hourly values of the long-term statistics, retrieved through `recorder/statistics_during_period`. They are kept permanently, unlike the exact readings that the recorder deletes after `purge_keep_days`, by default after 10 days.

Requirements:

- The sensor keeps long-term statistics. Sensors with `state_class: measurement` do.
- The sensor is not excluded from the recorder.

If something is missing, the bar gives the reason.

## Styles

You can switch at any time in the menu under “Style”, and the choice stays saved. In the editor under “Style when opened” you set which one applies as long as nothing was chosen in the menu.

| Style | Appearance |
|---|---|
| Dollhouse | Real walls, cut open at half height like a model house. Wooden floors, tiles in bathroom, kitchen and utility room, concrete in garage and carport. The temperature lies as a coloured glow on the floor, the house casts shadows according to the position of the sun. Default. |
| Thermal image | Like a thermal camera: the floor shows the gradient with soft transitions to the neighbouring rooms, warm air rises as a glowing veil. Rooms without a sensor are hatched. The legend shows the colour gradient. |
| Hologram | Glowing edges, a grid on the ground and a column of light per room, the warmer the higher, with the value above it. A scan plane moves slowly up and down. |
| Columns | Light slabs per room, the temperature as a coloured column with the value above it, the warmer the higher, with shadows. |
| Classic | The previous style with translucent coloured rooms. Only here the floor plan image appears. |

The displayed values, the legend colours, selecting by tapping and the red marking of open windows apply in all styles. The transparency slider mainly controls the roof.

## Spreading the floors

The button “Floors” at the top moves the floors apart smoothly, the roof lifts off and the name of each floor appears next to it. A second press brings them together again. The camera follows as long as you have not moved or zoomed yourself.

With more than one floor, the menu has the slider “Spread floors”. It lifts the upper floors and the roof, up to an additional 3.5 m per floor. This makes the rooms below fully visible. Rooms can still be tapped.

## Open windows and doors

In the editor you can assign any number of contacts to each room, such as `binary_sensor` with the device class window, door, garage door or opening. If one of them reports `on`, i.e. open, the edges of the room turn red. The label shows “Window open”, “Door open”, “Garage door open” or, if there are several, the number. The room list shows a red dot, the info panel the names of the open contacts.

Contacts have no long-term statistics, so they do not appear in the history.

## North arrow, sun and moon

You set where north is in the room editor: drag the north arrow at the top right of the plan towards north, or enter the angle in degrees next to it, clockwise from the top. The card assumes nothing here. Once north is set, a north arrow lies on the ground at the front left.

The sun itself is not drawn. Its light comes from the direction where it currently stands, calculated from the time and the location in the Home Assistant settings. In the history the light moves with the selected hour. If no location is set, the card uses the entity `sun.sun` in the live view.

The moon stands in its direction and shows the current phase, mirrored in the southern hemisphere. If it is above the horizon at night, the faint, cool night light comes from its direction, slightly brighter at full moon. The moon needs the location in the Home Assistant settings.

Without north set there is no north arrow and no moon, and the light then falls diagonally from the front. Sky, clouds, stars and the colour of the light still follow the time of day.

The switch “Sun, moon and north arrow” in the menu hides the north arrow and the moon and switches to even light diagonally from the front.

## Sky and light

The sky changes with the height of the sun between day, twilight and night. Clouds drift slowly along the horizon, white at noon, pink at sunset, dark at night. When the sun is low, its light turns warm. At twilight the stars appear little by little.

From sunset the rooms glow warmly from inside, and light falls on the ground in front of the outer walls of the ground floor. Garage, carport and storage room stay dark. In the thermal image and the hologram the rooms do not glow additionally, and the garden stays subdued there too, so that the values stand out.

In the history, sky, moon and light follow the selected hour. Without a location and without `sun.sun` the sky stays neutral and dark, without clouds and stars.

## Garden

Around the house there is a plot with lawn and hedge.

- A paved path leads to the room of the type Hallway, to its first outer wall, checked in the order bottom, right, left, top of the floor plan. Without a hallway with an outer wall it leads to the middle of the house on the bottom side.
- If the heat pump or the wallbox stands there, the path moves aside along the wall.
- A driveway leads to the short side of the carport, or of the garage if there is no carport. Without either there is no driveway.
- Up to five trees stand where there is space. The bottom right corner of the floor plan stays free because the default view looks at the house from there.
- The outdoor temperature board keeps clear of path and driveway.

The switch “Garden” in the menu hides path, driveway, hedge and trees. The ground then becomes a calm surface in the colour of the sky.

## Energy flow

In the editor under “Energy flow”, enter power sensors for the PV system, heat pump and wallbox. Each is optional, only what you enter is shown.

- In the editor under “Roof faces with PV modules” you set which roof faces carry the modules. The buttons show the faces of your roof shape with their compass direction, calculated from the orientation of the house. Several faces are possible, such as east and west. A hip roof offers all four faces, a mono-pitch roof its one face. On a flat roof the modules are tilted slightly to the chosen side, for several sides next to each other.
- Without a selection the modules lie on the face that points most towards south, towards north in the southern hemisphere, and flat on a flat roof. Without north set they lie on the bottom face of the floor plan, and the buttons then only show the sides.
- The more the system produces, the brighter the modules glow, measured against the peak power entered.
- The outdoor unit of the heat pump and the wallbox stand on the chosen side of the house, relative to the floor plan in the editor. If there is an extension at that place, the device moves in front of its outer wall. “Auto” puts the wallbox into the carport, otherwise into the garage, and if there is neither, to the right of the house.
- Above the modules and every device is a small label with the current value: PV, HP for the heat pump, and Wallbox. It turns towards the viewer and keeps its size when zooming.
- Lines with moving dots show the direction: from the modules into the house, from the house to the heat pump and the wallbox. More power means faster dots. Below 5 W the flow rests and the label turns grey.
- The info panel has the box “Energy” with all values.

The unit of the sensor is taken into account, such as W or kW. The history shows the hourly averages if the sensor keeps long-term statistics. The switch “Energy flow” in the menu hides all of this. If the roof is hidden, the modules and their line disappear too.

## Room editor

In the editor under “Floor plan, rooms and north”. The button “Full screen” turns it into a large workspace: the plan fills the screen, with north, floor, room list and the data of the selected room to the right. If the browser does not allow full screen, the workspace fills the editor window. Esc or “Exit full screen” takes you back.

| Action | Effect |
|---|---|
| Drag a room | move |
| Drag the handles at corners and edges | change the size, the dimensions are shown above the room |
| Draw a rectangle in a free area | new room, as an extension if entirely outside the main building |
| Click into empty space | clear the selection |
| Arrow keys | move the selected room by 10 cm, with Shift by 1 m |
| Del | delete the selected room |
| Ctrl+Z, Undo | take back the last step |
| Ctrl+Y or Ctrl+Shift+Z, Redo | restore the step |
| Snap | edges snap to neighbouring rooms and the edge of the house, a blue line shows where. Elsewhere a 10 cm grid applies. |
| Copy rooms from | copies position, size and type of the rooms of another floor, without names, colours and sensors. If the floor already has rooms, choose Replace or Add. |

On a Mac the Command key is used instead of Ctrl. The keys work once you have clicked into the plan. In text fields the undo of the browser applies.

Values can also be typed exactly in the fields of the selected room. Room names are optional. Without a name the card shows “Room 1”, “Room 2” and so on.

## Adding a floor plan

1. Put the floor plan as PNG or JPG into `/config/www/`, for example `/config/www/grundriss_eg.png`
2. Enter it for the floor in the editor: `/local/grundriss_eg.png`
3. Set house width and house depth in metres. The image is stretched to this area, so it should show the floor plan without margins.
4. Draw rooms, or create them with “+ Room” and drag them to the right place

## Extensions

“+ Extension” creates a room next to the main building, at the first free place on the right, bottom, left or top. The dashed frame in the drawing area marks the main building. If a room lies further out, the drawing area grows with it. The roof only covers the main building.

## Room types

Free text field with suggestions. Rooms without a sensor appear in the colour of their type, and each room can also have its own colour. In YAML the German names shown in brackets are also valid.

| Type | Use |
|---|---|
| Living space (Wohnraum) | default |
| Hallway (Flur) | circulation area |
| Stairwell (Treppenhaus) | stairs |
| Bathroom (Bad) | wet area |
| Kitchen (Küche) | kitchen |
| Utility room (Wirtschaftsraum) | housekeeping, technical equipment |
| Storage room (Abstellraum) | storage |
| Garage | closed garage |
| Carport | open, shown more translucent |
| Extension (Anbau) | conservatory, extension |

## Size in the dashboard

By default the card is as high as the visible area below the header.

- Panel view: the card fills the whole area of the dashboard. Set the view to the type “Panel” for this.
- Sections view: the card takes up the whole width of the section. If you set a number of rows, it fills exactly that area.
- In the preview of the card editor and in edit mode it stays 620 pixels high.

If the card is narrower than 640 pixels, the info panel moves below the image.

## Configuration in YAML

```yaml
type: custom:house-3d-card
title: Indoor climate
opacity: 40
display: temp          # temp, hum, both, fluct
style: dollhouse       # dollhouse, thermal, hologram, columns, classic
house:
  width: 12
  depth: 10
roof:
  type: gable          # flat, gable, hip, mono
  height: 3
  overhang: 0.4
  axis: x              # ridge direction for gable and mono
outdoor:
  temp_entity: sensor.aussentemperatur
orientation:
  north_arrow: 225     # north arrow in the floor plan, degrees clockwise from the top
energy:
  pv_entity: sensor.pv_leistung
  pv_peak: 10          # peak power in kWp
  pv_faces: [bottom]   # roof faces with modules: top, right, bottom, left
  heatpump_entity: sensor.waermepumpe_leistung
  heatpump_side: right # top, right, bottom, left
  wallbox_entity: sensor.wallbox_leistung
  wallbox_side: auto   # auto, top, right, bottom, left
fluctuation:
  hours: 24
history:
  hours: 168
floors:
  - name: Ground floor
    height: 2.6
    floorplan: /local/grundriss_eg.png
    rooms:
      - name: Living room
        x: 0
        z: 0
        w: 6
        d: 5
        temp_entity: sensor.wohnzimmer_temperatur
        hum_entity: sensor.wohnzimmer_luftfeuchtigkeit
        contacts:
          - binary_sensor.fenster_wohnzimmer
          - binary_sensor.terrassentuer
      - name: Carport
        type: Carport
        x: 12.2
        z: 0
        w: 3
        d: 6
```

### Options

| Option | Values | Default | Meaning |
|---|---|---|---|
| `title` | text | empty | Heading |
| `opacity` | 5 to 100 | 40 | Transparency of the rooms in percent |
| `display` | temp, hum, both, fluct | temp | Values when opened |
| `style` | dollhouse, thermal, hologram, columns, classic | dollhouse | Style when opened: dollhouse, thermal image, hologram, columns, classic |
| `house.width` | 3 to 40 | 12 | House width in m |
| `house.depth` | 3 to 40 | 10 | House depth in m |
| `roof.type` | flat, gable, hip, mono | gable | Roof shape |
| `roof.height` | 0.2 to 10 | 3 | Roof height in m |
| `roof.overhang` | 0 to 2 | 0.4 | Roof overhang in m |
| `roof.axis` | x, z | x | Ridge direction |
| `outdoor.temp_entity` | entity | empty | Outdoor temperature |
| `orientation.north_arrow` | 0 to 359 | empty | Direction of the north arrow in the floor plan in degrees, clockwise from the top: 0 top, 90 right, 180 bottom, 270 left. Empty: not set |
| `energy.pv_entity` | entity | empty | Power of the PV system |
| `energy.pv_peak` | 0.1 to 10000 | 10 | Peak power in kWp, determines the brightness of the modules |
| `energy.pv_faces` | list of top, right, bottom, left | empty | Roof faces with modules, named after the side of the floor plan towards which the face slopes. Empty: automatic |
| `energy.heatpump_entity` | entity | empty | Power of the heat pump |
| `energy.heatpump_side` | top, right, bottom, left | right | Side in the floor plan |
| `energy.wallbox_entity` | entity | empty | Power of the wallbox |
| `energy.wallbox_side` | auto, top, right, bottom, left | auto | Side in the floor plan, auto: carport or garage |
| `fluctuation.hours` | 0 to 8760 | 24 | Period of the variation, 0 switches it off |
| `history.hours` | 0 to 26280 | 0 | Period of the history, 0 switches it off |
| `floors[].name` | text | Floor | Name |
| `floors[].height` | 1.5 to 6 | 2.6 | Storey height in m |
| `floors[].floorplan` | path | empty | Floor plan image |
| `rooms[].name` | text | empty | empty means numbering |
| `rooms[].type` | text | Wohnraum | Room type |
| `rooms[].color` | #rrggbb | empty | own colour |
| `rooms[].x`, `rooms[].z` | number | 0 | top left corner in m, negative for extensions |
| `rooms[].w`, `rooms[].d` | number | 3 | Width and depth in m |
| `rooms[].temp_entity` | entity | empty | Temperature |
| `rooms[].hum_entity` | entity | empty | Humidity |
| `rooms[].contacts` | list of entities | empty | Window and door contacts |

For `climate` entities, `current_temperature` and `current_humidity` are used, not the target value.

## Colour scales

| Temperature | Colour |
|---|---|
| up to 15 °C | blue |
| 15 to 18 °C | light blue |
| 18 to 22 °C | green |
| 22 to 25 °C | yellow |
| above 25 °C | orange |

| Humidity | Colour |
|---|---|
| up to 30 % | orange, dry |
| 30 to 40 % | light green |
| 40 to 60 % | green |
| 60 to 70 % | yellow |
| above 70 % | blue, humid |

Numbers appear in the format of your language setting in Home Assistant.

## Technical notes

- Three.js 0.160.0 (MIT license) is included as `three.module.min.js` next to the card and works without internet. When installing by hand, copy both files into the same folder. If the file is missing, Three.js is loaded from `unpkg.com`, or alternatively from `cdn.jsdelivr.net`.
- The card stores the menu settings in the user data of Home Assistant through `frontend/set_user_data`, under the key `house_3d_card`, or `house_3d_card:Title` for a card with a title.
- Drawing only happens when something changes. Exceptions are continuous rotation, an active energy flow and the scan plane in the hologram, the latter at about 25 frames per second. All of this pauses outside the visible area.
- Dollhouse and columns calculate shadows, also of hedge and trees. On very weak devices thermal image, hologram or classic are more economical.
- Position and phase of the moon follow the formulas of Astronomy Answers (aa.quae.nl), as also used by the SunCalc library.
- If the card is not shown for more than 15 seconds, it releases the 3D graphics. This way the browser does not hit its limit for simultaneous 3D views.
- The editor uses its own input fields and does not depend on internal elements of Home Assistant.
- The earlier setting `orientation.north`, the compass direction of the top edge of the floor plan, is still read and converted into the north arrow. The editor used to set the earlier default value 0 without asking, so it counts as not set.

## License

GNU General Public License v3.0 (GPL-3.0), see [LICENSE](LICENSE). Three.js is under the MIT license.
