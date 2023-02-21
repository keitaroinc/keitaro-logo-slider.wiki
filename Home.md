Welcome to the [Logo Slider by Keitaro](https://github.com/keitaroinc/keitaro-logo-slider) Wiki. It includes all the relevant information about usage, features and customization options.

![keitaro-logo-slider-cover](https://user-images.githubusercontent.com/359855/220407689-f7eeba16-050e-446d-8149-60146911e1f9.png)

# Introduction

[Logo Slider by Keitaro](https://github.com/keitaroinc/keitaro-logo-slider) is a WordPress plugin that allows for creating logo slider (carousel) blocks in WordPress. These blocks can contain unlimited number of logo images with custom ordering, multiple slides, custom background color, custom slider arrows color and more.

All available features and customization options are noted below.

# Features

![Screenshot from 2023-02-21 13-16-57](https://user-images.githubusercontent.com/359855/220343777-817629e3-27cc-4d38-99f5-418a7f3f1416.png)

## Unit

Slider Options include a setting for the slider unit. This unit is used while calculating the size of the elements within the slider. The user can select between Pixels (`px`), the font size of the parent element (`em`) or the font size of the root element (`rem`).

Based on the initial Unit, things might look bigger or smaller on the screen.

## Transitions

Slides can have different transition effects. The slider transition control allows for setting the preferred slide transition effect. The following three options are available.

- Slide
- Fade
- Slide + Fade 

## Title

Each slider block can have a custom title element. The title is editable by the user as a standard text element in WordPress. It is also tied to a set of options, that become available upon checking "Show Title".

![Screenshot from 2023-02-21 13-23-06](https://user-images.githubusercontent.com/359855/220344119-8d39cfbb-23b5-4ac8-8fd7-cbad12f3c993.png)

Title Options includes the following settings:

- **Padding** - set padding to all four sides of the title element block
- **Top Position** - move the title vertically, which allows for setting the slider above other elements on the page 
- **Blur Background** - set a backdrop blur filter to the title element block
- **Blur Size** - set the amount of backdrop blur

If you don't want to see a slider title, just uncheck "Show Title".

## Logo Options

![Screenshot from 2023-02-21 13-17-20](https://user-images.githubusercontent.com/359855/220343269-b270705b-5a9f-4ed8-95a3-d923bb874125.png)

Each slider can have an infinite number of logo images, which can be added through the standard [Media Library](https://wordpress.org/documentation/article/media-library-screen/) flow. The user can either upload a new set of logo images from scratch or add logo images within the existing gallery. 

The total amount of logos in the slider gallery, determines the maximum number of logos per slide.

Aside from the "Logos per Slide" control, there are options for setting the **maximum width** and **maximum height** of the logo images. Since the setting is based on the slider Unit, there are plenty of combinations for precise control over the sizing of the logo images.

## Colors

![Screenshot from 2023-02-21 13-17-53](https://user-images.githubusercontent.com/359855/220343646-8780bc11-ae03-4326-a455-e531019c7edd.png)

In terms of color customization, the slider offers two options. The user can customize the background color of the slider container, as well as the color of the slide control arrow. These custom colors can also be translucent. 

# Default Settings

- Title: `Trusted by`

## Slider Options

- Unit: `rem`
- Transition: `Slide + Fade`
- Transition Interval (milliseconds): `5000`
- Show Title: `true`

## Logo Options

- Logos per Slide: `3`
- Maximum Logo Width: `5`
- Maximum Logo Height: `5`

## Color Options

- Slider Background: `#ffffff`
- Arrow Color: `#ffffff`

## Title Options

- Padding: `1`
- Top Position: `0`
- Blur Background: `true`
- Blur Size: `1`

# How to use

Download the latest [stable release](https://github.com/keitaroinc/keitaro-logo-slider/releases) from GitHub and install it in WordPress. Activate the plugin, afterwards.

Once the plugin is activated, you can find Logo Slider by Keitaro in the block inserter list and you can add it to any content block.

You can add one or multiple sliders per page. Each slider has a unique identifier and should work independently of the others.

# Technology Stack

- [Bootstrap](https://getbootstrap.com/docs/5.2/getting-started/introduction/) 5.2.3
- [WordPress Scripts](https://www.npmjs.com/package/@wordpress/scripts) 25.4.0

# Troubleshooting

Sometimes when changes are made to the core features of the plugin, existing blocks created with an older version, might appear to have errors in the Edit screen. The error is usually: `This block contains unexpected or invalid content.` If that is the case, clicking the `Attempt Block Recovery` button should do the trick and restore the slider block. Remember to save the changes upon the recovery!

In very rare cases, Attempt Block Recovery might not be sufficient and you might need to recreate the block from scratch.

If you notice anything issue, please [report it](https://github.com/keitaroinc/keitaro-latest-content/issues) on GitHub.

# Contributions

If you're interested in contributing, feel free to fork the repository and submit a [Pull Request](https://github.com/keitaroinc/keitaro-logo-slider/pulls). 