This is a list of the content types available and a list of the content values for each.  
- [Rect](#Rect)
- [Label](#Label)
- [Image](#Image)
- [Lottie Animation](#Lottie-Animation)
- [Nima Actor](#Nima-Actor)
- [Flare Actor](#Flare-Actor)
- [Desktop Embedding](#Desktop-Embedding)
- [Coding Rolodex](#Coding-Rolodex)
- [Main Title Slide](#Main-Title-Slide)
- [Team Photos](#Team-Photos)
- [Supported Platforms](#Supported-Platforms)
- [Flutter Pillars](#Flutter-Pillars)

# Rect
**_type value_**: `"rect"`  
**_description_**:  A rectangle filled with a solid color  

Content Values:
- [fill](#fill)

### fill
**_description:_** The fill color of the rectangle  
**_type:_** string representing a color in `0xAARRGGBB` or `#RRGGBBAA` format.  

# Label
**_type value_**: `"label"`  
**_description_**:  Content that displays a text label

Content Values:
- [text](#text)
- [font_color](#font_color)
- [font_size](#font_size)
- [line_height](#line_height)
- [letter_spacing](#letter_spacing)
- [text_align](#text_align)
- [font_family](#font_family)
- [strike_through](#strike_through)
- [italic](#italic)
- [align](#align)

### text
**_description:_** The text of the label.  
**_type:_** string

### font_color
**_description:_** The color of the font.  
**_type:_** string representing a color in `0xAARRGGBB` or `#RRGGBBAA` format.  

### font_size
**_description:_** The size of the font.  
**_type:_** number  

### line_height
**_description:_** The line height of the label.  
**_type:_** number  

### letter_spacing
**_description:_** The letter spacing of the font.  
**_type:_** number  

### text_align
**_description:_** The text alignment for the label.  Must be `"start"`, `"end"`, or `"center"`  
**_type:_** string  

### font_family
**_description:_** The font family of the label.  The font must be available in the assets.  
**_type:_** string  

### strike_through
**_description:_** A boolean value that specifies if the label should have a strike through it.  
**_type:_** boolean    

### italic
**_description:_** A boolean value that specifies if the label should be italicized.  
**_type:_** boolean  

### align
**_description:_** Specifies how the text should align within its bounding box.  The value must be one of the values specified in [align_utils.dart.](https://github.com/flutter/slideplayer/blob/master/flutter_app/lib/utils/align_utils.dart)  
**_type:_** string  

# Image
**_type value_**: `"image"`  
**_description_**:  Content that displays an image.

Content Values:  
- [file](#file)
- [asset](#asset)
- [fit](#fit)
- [evict](#evict)

### file
**_description:_** Specifies the image file on disk that is used.  
**_type:_** string  

### asset
**_description:_** Specifies the image file from the assets that is used.  
**_type:_** string  

### fit
**_description:_** Specifies the box fit for the image.  The value must be one of the values specified in [image_utils.dart.](https://github.com/flutter/slideplayer/blob/master/flutter_app/lib/utils/image_utils.dart)  
**_type:_** string  
**_default:_** `contain`  

### evict
**_description:_** Specifies if the image should be evicted from the cache before loading.
**_type:_** boolean  
**_default:_** `false`  

# Lottie Animation
**_type value_**: `"lottie_animation"`  
**_description_**:  Content that displays a Lottie animation.

Content Values:  
- [file](#file-lottie)
- [asset](#asset-lottie)

### <a name="file-lottie">file
**_description:_** Specifies the lottie file on disk that is used.  
**_type:_** string  

### <a name="asset-lottie">asset
**_description:_** Specifies the lottie file from the assets that is used.  
**_type:_** string  

# Nima Actor
**_type value_**: `"nima_actor"`  
**_description_**:  Content that displays a 2Dimensions Nima actor.

Content Values:  
- [asset](#asset-nima)
- [animation_name](#animation_name-nima)

### <a name="asset-nima">asset
**_description:_** Specifies the Nima file from the assets that is used.  
**_type:_** string  

### <a name="animation_name-nima">animation_name
**_description:_** Specifies the name of the animation to play.  
**_type:_** string

# Flare Actor
**_type value_**: `"flare_actor"`  
**_description_**:  Content that displays a 2Dimensions Flare actor.

Content Values:  
- [asset](#asset-flare)
- [animation_name](#animation_name-flare)

### <a name="asset-flare">asset
**_description:_** Specifies the Flare file from the assets that is used.  
**_type:_** string  

### <a name="animation_name-flare">animation_name
**_description:_** Specifies the name of the animation to play.  
**_type:_** string

# Desktop Embedding
**_type value_**: `"desktop_embedding"`  
**_description_**:  Content that displays the default flutter app.  Good example of custom content.

Content Values:  
none  

# Coding Rolodex
**_type value_**: `"coding_roldex_screen"`  
**_description_**:  Content that displays what coding should be in a rolodexical style.  Good example of custom content.

Content Values:  
none  

# Main Title Slide
**_type value_**: `"main_title_slide"`  
**_description_**:  The main title slide from the Flutter Live '18 presentation.  Displays welcome in a many languages and has some neat glitch animations.

Content Values:  
- [word_list](#word_list-main-title-slide)
- [line_height](#line_height-main-title-slide)
- [scroll_to](#scroll_to-main-title-slide)

### <a name="word_list-main-title-slide">word_list
**_description:_** The list of words that will be displayed.  
**_type:_** List\<string\>  

### <a name="line_height-main-title-slide">line_height
**_description:_** The line height between each word in the list of words.  
**_type:_** number  

### <a name="scroll_to-main-title-slide">scroll_to
**_description:_** The position in the list that the list will auto-scroll to over an hour.  
**_type:_** number  

# Team Photos
**_type value_**: `"team_photos"`  
**_description_**:  The team photos slide from the Flutter Live '18 presentation.  Displays the team photos in a square mosaic style.

Content Values:  
- [row_count](#row_count-team-photos)
- [column_count](#column_count-team-photos)
- [seed](#seed-team-photos)
- [shuffle_initial](#shuffle_initial-team-photos)
- [min_shown_duration_milliseconds](#min_shown_duration_milliseconds-team-photos)
- [extra_shown_duration_max_milliseconds](#extra_shown_duration_max_milliseconds-team-photos)
- [blink_duration_milliseconds](#blink_duration_milliseconds-team-photos)
- [colors](#colors-team-photos)
- [photo_files](#photo_files-team-photos)

### <a name="row_count-team-photos">row_count
**_description:_** The number of photos in each row of the mosaic.    
**_type:_** int  

### <a name="column_count-team-photos">column_count
**_description:_** The number of photos in each column of the mosaic.    
**_type:_** int  

### <a name="seed-team-photos">seed
**_description:_** The seed that will be used to randomize the list of photos.  
**_type:_** int  

### <a name="shuffle_initial-team-photos">shuffle_initial
**_description:_** Whether or not the initial generated list of photos should be shuffled.  
**_type:_** boolean  
**_default:_** `false`  

### <a name="min_shown_duration_milliseconds-team-photos">min_shown_duration_milliseconds
**_description:_** The minimum number of milliseconds that a photo will be shown.  
**_type:_** int  
**_default:_** `4000`  

### <a name="extra_shown_duration_max_milliseconds-team-photos">extra_shown_duration_max_milliseconds
**_description:_** The maximum number of extra milliseconds that a photo will be shown.  This is a random number of milliseconds added to the minimum duration.  
**_type:_** int  
**_default:_** `2500`  

### <a name="blink_duration_milliseconds-team-photos">blink_duration_milliseconds
**_description:_** The number of milliseconds that a photo will blink for before showing the next photo.  
**_type:_** int  
**_default:_** `250`  

### <a name="colors-team-photos">colors
**_description:_** A list of strings that represent the background colors of the mosaic tiles.  Colors should be in the format 0xAARRGGBB.  
**_type:_** List\<string\>  

### <a name="photo_files-team-photos">photo_files
**_description:_** A list of strings that represent paths to the image files to be used in the mosaic.  This path should be relative to your dynamic files folder.  
**_type:_** List\<string\>  

# Supported Platforms
**_type value_**: `"supported_platforms"`  
**_description_**:  The supported platforms slide from the Flutter Live '18 presentation.  Loops through a list of supported platforms wit a PageView.

Content Values:  
- [default_page](#default_page-supported_platforms)
- [init_change_duration_millis](#init_change_duration_millis-supported_platforms)
- [page_change_duration_millis](#page_change_duration_millis-supported_platforms)
- [page_change_animation_duration_millis](#page_change_animation_duration_millis-supported_platforms)
- [page_change_curve](#page_change_curve-supported_platforms)
- [title_font_size_min](#title_font_size_min-supported_platforms)
- [title_font_size_max](#title_font_size_max-supported_platforms)
- [image_height_min](#image_height_min-supported_platforms)
- [image_height_max](#image_height_max-supported_platforms)
- [container_height_min](#container_height_min-supported_platforms)
- [container_height_max](#container_height_max-supported_platforms)
- [viewport_fraction](#viewport_fraction-supported_platforms)
- [title_top_padding](#title_top_padding-supported_platforms)
- [title_font_color](#title_font_color-supported_platforms)
- [cell_data](#cell_data-supported_platforms)
- [debug_colors](#debug_colors-supported_platforms)

### <a name="default_page-supported_platforms">default_page
**_description:_** The default page that the slide will start on.  
**_type:_** int  
**_default:_** `1`  

### <a name="init_change_duration_millis-supported_platforms">init_change_duration_millis
**_description:_** The number of milliseconds the initial page is shown before animating to the next page of the PageView.   
**_type:_** int  
**_default:_** `1500`  

### <a name="page_change_duration_millis-supported_platforms">page_change_duration_millis
**_description:_** The number of milliseconds a page is shown before animating to the next page of the PageView.  
**_type:_** int  
**_default:_** `1500`  

### <a name="page_change_animation_duration_millis-supported_platforms">page_change_animation_duration_millis
**_description:_** The number of milliseconds spent animating from one page to another.  
**_type:_** int  
**_default:_** `800`  

### <a name="page_change_curve-supported_platforms">page_change_curve
**_description:_** The curve for the page animation.  Must match one of the options available in the [curve_utils.dart](https://github.com/flutter/slideplayer/blob/master/flutter_app/lib/utils/curve_utils.dart) file.  
**_type:_** string    
**_default:_** `linear`  

### <a name="title_font_size_min-supported_platforms">title_font_size_min
**_description:_** The minimum font size of the tile of each page.  
**_type:_** number  

### <a name="title_font_size_max-supported_platforms">title_font_size_max
**_description:_** The maximum font size of the tile of each page.  
**_type:_** number  

### <a name="image_height_min-supported_platforms">image_height_min
**_description:_** The minimum image size of the tile of each page.  
**_type:_** number  

### <a name="image_height_max-supported_platforms">image_height_max
**_description:_** The maximum image size of the tile of each page.  
**_type:_** number  

### <a name="container_height_min-supported_platforms">container_height_min
**_description:_** The minimum image size of the container of each page.  
**_type:_** number  

### <a name="container_height_max-supported_platforms">container_height_max
**_description:_** The maximum image size of the container of each page.  
**_type:_** number  

### <a name="viewport_fraction-supported_platforms">viewport_fraction
**_description:_** The viewport fraction of the PageView.  
**_type:_** number  

### <a name="title_top_padding-supported_platforms">title_top_padding
**_description:_** The top padding between the image and title of each page.  
**_type:_** number  

### <a name="title_font_color-supported_platforms">title_font_color
**_description:_** The font color of the title of each page.  It should be in the format `0xAARRGGBB`.  
**_type:_** string  

### <a name="cell_data-supported_platforms">cell_data
**_description:_** A list of JSON objects that contain the title and image path for each page.  The key for the title is `title`, and the key for the image is `filepath` and they are both strings.  The image path should be relative to your dynamic files folder.  
**_type:_** List\<Object\>  

### <a name="debug_colors-supported_platforms">debug_colors
**_description:_** Enable or disable debug colors.  
**_type:_** boolean  
**_default:_** `false`  

# Flutter Pillars
**_type value_**: `"flutter_pillars"`  
**_description_**:  The flutter pillars slide from the Flutter Live '18 presentation.  Displays the four pillars and zooms in on each.  Good example of custom content utilizing advancement steps.

Content Values:  
This slide is very nuanced, an there are far too many values for this content type to list for this slide.  We recommend just diving into presentation file and the dart file and playing around with the values.
