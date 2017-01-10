### Introduction
We trying to use [Google Fonts](https://www.google.com/fonts) during our design and development process. It's simplest way to add to your site fonts and it's a guarantee of quality and compatibility. When we need to use custom fonts our choice is [https://www.fontsquirrel.com/tools/webfont-generator](https://www.fontsquirrel.com/). So here is some guide of how to use these tools.

### Content
[How to add one or few fonts with Google Fonts]()

[How to use Google Fonts locally]()

[How to use custom fonts]()

[How to make web-fonts look similar on all platforms]()

### How to add one or few fonts with Google Fonts
Go to [Google Fonts](https://fonts.google.com).

![image](http://g.recordit.co/DWOFRmiDMU.gif)

1. Find and add fonts

2. Choose only necessary font-styles and settings(Light, Regular, Bold). Don't use Cyrillic extended, because for most of cases simple Cyrillic version will be enough. Extended versions support symbols of rare alphabetes which contain 	out-of-date and church letters. Some of them are still being used by settlements from Far East and Syberia.

3. Copy and paste link to the fonts in  your project

```
<link href="https://fonts.googleapis.com/css?family=Open+Sans:400,700|Roboto:400,700" rel="stylesheet">
```

Double check with designer if you found more than 2 custom fonts with more than 3 different styles, because it will affect on page load speed.

### How to use Google Fonts locally

We are using  [https://google-webfonts-helper.herokuapp.com](https://google-webfonts-helper.herokuapp.com/fonts) tor downloading prepared fonts based on Google fonts database.

![image](http://g.recordit.co/tsyrGtIJ9s.gif)

1. Find font
2. Choose styles
3. Copy CSS
4. Download kit

To use these fonts at Ruby on Rails application copy these files from archieve to assets/fonts directory and also create additional file `fonts.css.scss` in `assets/stylesheets/application` and paste here css from 3rd step. Last thing is to replace path to the fonts to work with asset helper. 

```css
@font-face {
  font-family: 'Poiret One';
  font-style: normal;
  font-weight: 400;
  src: url(font_path('poiret-one-v4-cyrillic_latin-regular.eot')); /* IE9 Compat Modes */
  src: local('Poiret One'), local('PoiretOne-Regular'),
       url(font_path('poiret-one-v4-cyrillic_latin-regular.eot?#iefix')) format('embedded-opentype'), /* IE6-IE8 */
       url(font_path('poiret-one-v4-cyrillic_latin-regular.woff2')) format('woff2'), /* Super Modern Browsers */
       url(font_path('poiret-one-v4-cyrillic_latin-regular.woff')) format('woff'), /* Modern Browsers */
       url(font_path('poiret-one-v4-cyrillic_latin-regular.ttf')) format('truetype'), /* Safari, Android, iOS */
       url(font_path('poiret-one-v4-cyrillic_latin-regular.svg#PoiretOne')) format('svg'); /* Legacy iOS */
}
```

### How to use custom fonts

Sometimes you need to use custom fonts which not present at Google Fonts. For this cases we preffered to use [Font Squirrel](https://www.fontsquirrel.com/tools/webfont-generator). It's very popular and user friendly web-service for converting fonts for web usage. You can find a lot of settings for convertation in expert mode. But pay attention when you use services like that you will not get 100% the same quality as original web font.

![image](https://cloud.githubusercontent.com/assets/2697570/21801540/dab617ae-d743-11e6-80d1-711a2456ba08.png)

### How to make web-fonts look similar on all platforms

Probably someone of you already mentioned that fonts rendering on macOS, Linux and Windows are different. On macOS and Linux fonts looks bolder.

*Windows*
![image](https://cloud.githubusercontent.com/assets/2697570/21802234/a8e049c2-d746-11e6-9f05-15fd5d52740a.png)

*Mac without hack*
![image](https://cloud.githubusercontent.com/assets/2697570/21802138/71cb42ca-d746-11e6-91f2-a6727745c440.png)

*Mac with hack*
![image](https://cloud.githubusercontent.com/assets/2697570/21802128/617d89aa-d746-11e6-86e1-fca43ec1f591.png)

So to prevent this problem and make fonts looks very similar on all platforms I suggest you to use [font-smoothing](https://developer.mozilla.org/en-US/docs/Web/CSS/font-smooth): antialiased. The font-smooth CSS property controls the application of anti-aliasing when fonts are rendered. 
Antialiased - smooth the font on the level of the pixel, as opposed to the subpixel. Switching from subpixel rendering to antialiasing for light text on dark backgrounds makes it look lighter.

```css
body {
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
}
```
