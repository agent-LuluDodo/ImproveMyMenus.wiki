Explanations for every config option in ImproveMyMenus.

# Cycle Button

A cycle button is a button with multiple values.

In the most basic buttons these values are either `ON` or `OFF`, but there are many more possibilities.

## Scrolling

Default: `ON`<br>
Vanilla: `ON`

Determines if scrolling will cycle values.
When enabled, scrolling up will select the previous value and scrolling down the next one.
(Yes, this is the Vanilla behavior. No, I don't know why it's like this)

## Show Alternatives

Default: `Alt`<br>
Vanilla: `Alt`

Pressing this modifier will show an alternative set of values, when supported by the button.
In Vanilla this only affects the "World Type".

## Next

Default: `Left Click`<br>
Vanilla: `Left Click`

Pressing this button will cycle to the next value.

## Previous

Default: `Shift Left Click`<br>
Vanilla: `Shift Left Click`

Pressing this button will cycle to the previous value.
This button takes priority over `Next`.

## Indicators

Default: `ON`<br>
Vanilla: `OFF`

One of the few bigger visual changes of this mod.
My intention behind this feature was to make gauging the number of available options easier and 
to provide an easier method to cycle through large numbers of values quickly.

Every indicator corresponds to one value of the button, 
and the currently selected one will be highlighted.

## Indicator

Default: `Left Click`<br>
Vanilla: `Unbound`

When set to anything other than `Unbound` hovering over an indicator will show a preview of the selected value.
Hovering over an indicator and pressing this button will select the hovered indicator.

## Switches

Default: `ON`<br>
Vanilla: `OFF`

Minecraft uses cycle buttons for everything even in places where other kinds of buttons would be more appropriate.
Enabling this features displays switches in some of these cases, greatly improving visually clarity.

## Dropdown

Default: `Unbound`<br>
Vanilla: `Unbound`

This is another big feature, but I'm not really happy with it. 
That's also why I didn't mention it under "Features".
But I decided to leave it in the mod since I had already coded it.

When pressing the selected button a dropdown will open allowing you to select one of the possible values.
You can navigate the dropdown by scrolling or directly clicking on the desired button.
Pressing enter will save changes made and close the dropdown.
Clicking next to the buttons or pressing escape will close the dropdown and discard any changes made.

## On-Off Colors

Default: `ON`<br>
Vanilla: `OFF`

This colors the words `ON` and `OFF` green and red, respectively. (This is a small simplification)

This isn't limited to cycle buttons, but usually only affects them.

## Random Colors

Default: `OFF`<br>
Vanilla: `OFF`

Also, not really happy with this one, the set of possible colors is pretty small, so duplicates occur way too often.
I might rework this in the future.

Assigns a deterministic random color to every possible value, helping differentiate between values at a glance.

# Sliders

## Max Indicators

Default: `5`<br>
Vanilla: `0FF`

The maximum number of indicators to show.
Settings this to `0FF` will completely disable slider indicators.

## Highlights

Default: `OFF`<br>
Vanilla: `OFF`

Turning this on highlights the currently selected indicator, as in the value you would select by clicking.

## Spacing

Default: `Visual`<br>
Vanilla: `Area`

Spacing determines the position of discrete values inside a slider.

"Visual" spacing leaves equal space between consecutive values.<br>
"Area" spacing assigns each value an area of equal size, leading to bigger spaces at the edge of a slider.<br>
"Mixed" spacing uses area spacing to detect clicks, but visual spacing to show values.

## Enum Spacing

Default: `Mixed`<br>
Vanilla: `Mixed`

The same as spacing but for non-number values.

The only slider with enum spacing in Vanilla is the "Profile" slider in "Video Settings".

## Snap

Default: `On Release`<br>
Vanilla: `Vanilla`

Determines at which moment in time a slider should snap to the nearest discrete value.

The Vanilla behavior for some sliders is very weird, they snap after not moving for 600ms, 
even if you are still holding them. Otherwise, it's the same as On Release.

"On Release" snaps as the name says, upon releasing the slider.<br>
"While Dragging" snaps, while you are still dragging the slider, jumping between values.

## Force Cursor

Default: `ON`<br>
Vanilla: `OFF`

When leaving the area of a slider the cursor changes back to the default cursor, 
even if you are still dragging the slider. 
This forces the cursor to stay the arrow until you release the slider.

# Text Boxes

## Solid Cursor

Default: `While Typing`<br>
Vanilla: `Never`

Determines when the cursor should blink, settings this to "Always" disables blinking.
"While Typing" displays a solid cursor while the user types, edits the text.
"Never" always show the blinking cursor.

## Blink Interval

Default: `300ms`<br>
Vanilla: `300ms`

Changing this changes how quickly the cursor blinks.
A value of "300ms" means the cursor changes state every 300 milliseconds.

## Consistent Highlighting

Default: `ON`<br>
Vanilla: `OFF`

The highlighted area in vanilla depends on the directing it was highlighted in.
Turning this on will always highlight the same area for the same selected text.

# Lists

## Scroll

Default: `Prefer Parent`<br>
Vanilla: `Only Parent`

Changes which elements have priority when scrolling.

"Vanilla" only scrolls the parent element (e.g. a list), even if that list can't be scrolled.<br>
"Prefer Parent" scrolls the child element (e.g. a button) if the list can't be scrolled.<br>
"Prefer Children" also scrolls the child element if the list can be scrolled.

## Scrollbar Click

Default: `Jump`<br>
Vanilla: `Vanilla`

Determines the action to perform upon clicking the black area of a scrollbar.

"Vanilla" is a mix of "Drag" and "Jump".
"Drag" behaves as if you clicked on the scrollbar handle.
"Scroll Page" scrolls a page up/down depending on the position you clicked.
"Jump" jumps to the clicked position and allows dragging from there.

## Force Cursor

Default: `ON`<br>
Vanilla: `OFF`

When dragging the scrollbar handle outside the scrollbar area, the cursor loses its arrow shape.
Turning this on fixes that behavior and forces the cursor to remain an arrow until you release the handle.

## Accurate Hovering

Default: `ON`<br>
Vanilla: `OFF`

Vanilla changes the cursor to the hand when hovering 1px to the right of a scrollbar.

Turing this on fixes that discrepancy.

## Support Page Up/Down

Default: `ON`<br>
Vanilla: `OFF`

Provides support for the "Page Up" and "Page Down" keys.
Pressing "Page Up" will scroll one screen upwards, 
pressing "Page Down" will do the inverse.

## Page Overlap

Default: `10px`<br>
Vanilla: `N/A`

The amount of overlap after scrolling one page up/down, in pixels.
This prevents text at the edge of the screen from being unreadable.

# Other

## Zoom

Default: `Everywhere`<br>
Vanilla: `In Video Settings`

While coding this mod, I discovered that you can zoom inside the Video Settings screen,
by pressing control and scrolling.
I decided to add a bit of customization to this behavior.

"Nowhere", disables this zooming behavior. 
"In Video Settings" only allows it in the named screen and
"Everywhere" allows it everywhere.

## Unblur Video Settings

Default: `ON`<br>
Vanilla: `OFF`

Unblurs the background in the "Video Settings" screen.
This helps see how different settings affect the visual clarity, 
without having to close and reopen the settings.

## Improve Debug Options

Default: `ON`<br>
Vanilla: `OFF`

I really don't like the Vanilla "Debug Options", the tri-state toggle it uses feels very unintuitive, at least for me.
So I decided to redesign this toggle, additionally I added translations for all Vanilla options, 
since they look better than raw ids.

Another thing I noticed while testing my changes is that closing the "Debug Options" screen always returns to
the title screen or in-game menu, so I also fixed that, making it return to the previous screen.

## Improve Social Interactions

Default: `ON`<br>
Vanilla: `OFF`

Replaces the buttons emulating tabs with proper tabs.

## Fix Onboarding Panorama Spinning

Default: `ON`<br>
Vanilla: `OFF`

Fixes [MC-308112](https://report.bugs.mojang.com/servicedesk/customer/portal/2/MC-308112).

Prevents the panorama from spinning prematurely.

## Independent Animations

Default: `ON`<br>
Vanilla: `OFF`

Fixes [MC-307860](https://report.bugs.mojang.com/servicedesk/customer/portal/2/MC-307860).

Unties the advancements screen fading from the frame rate. (Simulates the behavior at 60fps)

## Menu Framerate

Default: `60`<br>
Vanilla: `60`

Sets the framerate while in menus.