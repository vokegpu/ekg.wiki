# Overview

- Abstract widget, and abstract UI data

- Type

- Level

# Abstract widget, and abstract UI data

EKG has two layers of objects: `ekg::ui::abstract_widget`, and `ekg::ui::abstract`. Both are used together but with different purposes.

`ekg::ui::abstract` objects work as intermediary data between the user-programmer, and the `ekg::ui::abstract_widget`, which is used for processing the logic, and rendering.

This philosophy allows more control, and memory security for the application. While backing service tools handle the `ekg::ui::abstract_widget`, the user only has access to `ekg::ui::abstract`.

# Type

Type represents different widgets:

- `ekg::type::abstract` [refers to the abstract UI element.](https://github.com/vokegpu/ekg-ui-library/wiki/Abstract)

- `ekg::type::frame` [refers to the frame UI element](https://github.com/vokegpu/ekg-ui-library/wiki/Frame)

- `ekg::type::button` [refers to the button UI element](https://github.com/vokegpu/ekg-ui-library/wiki/Button) 

- `ekg::type::label` [refers to the label UI element](https://github.com/vokegpu/ekg-ui-library/wiki/Label)

- `ekg::type::slider` [refers to the slider UI element](https://github.com/vokegpu/ekg-ui-library/wiki/Slider)

- `ekg::type::slider2d` [refers to the slider 2D UI element](https://github.com/vokegpu/ekg-ui-library/wiki/Slider2d) 

- `ekg::type::checkbox` [refers to the frame UI element](https://github.com/vokegpu/ekg-ui-library/wiki/Checkbox) 

`ekg::type::textbox` 

`ekg::type::combobox` 

`ekg::type::listbox` 

`ekg::type::tab`

 `ekg::type::popup` 

`ekg::type::scroll`

# Level

# 
