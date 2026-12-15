# Slider

![Preview](/extras/preview.png)

# Description

A slider for *integer* and *decimal* fields.

This plug-in is now the same as [Slider with labels](https://github.com/surveycto/slider-label), published here under its original name so that forms using `custom-slider` keep working. For new forms, use `custom-slider-label`.

[![Download now](extras/download-button.png)](https://github.com/surveycto/slider/raw/master/slider.fieldplugin.zip)

# Data format

This field plug-in requires the `integer` or `decimal` field type.

The field value is the last value chosen on the slider. Nothing is stored until the respondent touches the slider.

# How to use

Set the field's *appearance* to `custom-slider(...)` with the parameters you need, and attach [slider.fieldplugin.zip](https://github.com/surveycto/slider/raw/master/slider.fieldplugin.zip) to the form.

    custom-slider(min=0, max=100)
    custom-slider(min=0, max=150, step=5, display_value=yes)

The parameters, the sample form and the rest of the documentation are in the [Slider with labels README](https://github.com/surveycto/slider-label#readme).

If you are updating a form from an earlier version of this plug-in, see [Updating a form from an earlier version](https://github.com/surveycto/slider-label/blob/master/extras/other-docs/advanced-usage.md#updating-a-form-from-an-earlier-version).

# More resources

* **Developer documentation**  
Instructions and resources for developing your own field plug-ins.  
[https://github.com/surveycto/Field-plug-in-resources](https://github.com/surveycto/Field-plug-in-resources)

* **User documentation**  
How to get started using field plug-ins in your SurveyCTO form.  
[https://docs.surveycto.com/02-designing-forms/03-advanced-topics/06.using-field-plug-ins.html](https://docs.surveycto.com/02-designing-forms/03-advanced-topics/06.using-field-plug-ins.html)
