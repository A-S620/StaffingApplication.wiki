Labels: https://kivymd.readthedocs.io/en/latest/components/label/index.html

TextField: https://stackoverflow.com/questions/48515214/python-how-add-a-datepicker-in-kv-file

BoxLayout: https://kivy.org/doc/stable/api-kivy.uix.boxlayout.html#

Centring Elements: https://stackoverflow.com/questions/35572211/how-to-center-buttons-in-kivy

Getting inputs from text fields: https://stackoverflow.com/questions/51177894/python-kivymd-get-data-from-textfields

Metrics: https://kivy.org/doc/stable/api-kivy.metrics.html

Get screen dimensions: https://www.sololearn.com/Discuss/1490781/python-kivy-get-screen-dimensions

Anchor Layout: https://kivy.org/doc/stable/api-kivy.uix.anchorlayout.html

Dropdown items: https://github.com/HeaTTheatR/KivyMD/wiki/Components-DropDownItem

Dropdown List: https://kivy.org/doc/stable/api-kivy.uix.dropdown.html

When creating the layout for a screen, add colour to layout elements to see what it will look like once components are added in:
![](https://github.com/AatikaSeedat/StaffingApplication/blob/Dev/Progress%20Pictures/Screenshot%202020-06-12%20at%2013.57.25.png)
To add colour
`canvas.before:
    Color:
        rgba: 1, 1, 0.35, 1  # blue
    Rectangle:
        pos: self.pos
        size: self.size`
