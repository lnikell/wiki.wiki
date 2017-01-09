### Introduction
We trying to use [Google Fonts](https://www.google.com/fonts) during our design and development process. It's simplest way to add to your site fonts and it's a guarantee of quality and compatibility. When we need to use custom fonts our choice is [https://www.fontsquirrel.com/tools/webfont-generator](https://www.fontsquirrel.com/). So here is some guide of how to use these tools.

### Content
[Add one or few fonts with Google Fonts]()

[Use Google Fonts locally]()


### Add one or few fonts with Google Fonts
Go to [Google Fonts](https://fonts.google.com).
![image](http://g.recordit.co/DWOFRmiDMU.gif)

1. Find and add fonts

2. Choose only necessary font-styles and settings(Light, Regular, Bold). Don't use Cyrillic extended, because for most of cases simple Cyrillic version will be enough. Extended versions support symbols of rare alphabetes which contain 	out-of-date and church letters. Some of them are still being used by settlements from Far East and Syberia.

3. Copy and paste link to the fonts in  your project

```
<link href="https://fonts.googleapis.com/css?family=Open+Sans:400,700|Roboto:400,700" rel="stylesheet">
```

Double check with designer if you found more than 2 custom fonts with more than 3 different styles, because it will affect on page load speed.

### Use Google Fonts locally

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

