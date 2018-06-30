1.---------[Getting Started](https://github.com/bisguzar/st3-devebkit/wiki/Turkish-(T%C3%BCrk%C3%A7e)#ba%C5%9Flarken)<br>
1.1.-------[Setup](https://github.com/bisguzar/st3-devebkit/wiki/Turkish-(T%C3%BCrk%C3%A7e)#kurulum)<br>
1.2.-------[Setup with Package Control](https://github.com/bisguzar/st3-devebkit/wiki/Turkish-(T%C3%BCrk%C3%A7e)#package-control-ile-kurulum)<br>
1.3.-------[Manuel Setup](https://github.com/bisguzar/st3-devebkit/wiki/Turkish-(T%C3%BCrk%C3%A7e)#manuel-kurulum)<br>
2.---------[Available Tools](https://github.com/bisguzar/st3-devebkit/wiki/Turkish-(T%C3%BCrk%C3%A7e)#kullan%C4%B1labilir-ara%C3%A7lar)<br>
2.1.-------[Autocomplete](https://github.com/bisguzar/st3-devebkit/wiki/Turkish-(T%C3%BCrk%C3%A7e)#otomatik-tamamlama)<br>
2.2.-------[Snippets](https://github.com/bisguzar/st3-devebkit/wiki/Turkish-(T%C3%BCrk%C3%A7e)#%C5%9Eablonlar)<br>
2.2.1.-----[Tab System](https://github.com/bisguzar/st3-devebkit/wiki/Turkish-(T%C3%BCrk%C3%A7e)#sekme-%C3%96rg%C3%BCs%C3%BC)<br>
2.2.2.-----[Parça Düzeni](https://github.com/bisguzar/st3-devebkit/wiki/Turkish-(T%C3%BCrk%C3%A7e)#par%C3%A7a-d%C3%BCzeni)<br>
2.2.3.-----[Dizem Düzeni](https://github.com/bisguzar/st3-devebkit/wiki/Turkish-(T%C3%BCrk%C3%A7e)#dizem-d%C3%BCzeni)<br>

# Getting started

Only thing you need is a Sublime Text in your computer to use devebkit Sublime Text plugin.

## Setup
### Setup with Package Control

We use a service called Package Control to manage Sublime Text plugins. You will be able to setup devebkit with Package Control soon.

### Manuel setup

With the menu option, open the folder which includes the packages through Preferences > Browse Packages.

**Option 1 -** Clone this repo into a folder.

**Option 2 -** Download this repo as .zip and export the content.

# Available Tools

## Autocomplete

devebkit is able to autocomplete deveb's terms right now. For example, if you write *<div dgnl* and then if you press <kbd>TAB</kbd> it will change the *dgnl* to *data-gnl*.

## Snippets

devebkit can help you at creating snippets of some deveb's features. Available features are limited with *Parça Düzeni, *Dizem Düzeni* and *Tab System* right now but we are working on to support all the features.
We use a little prefix to define devebkit's snippets. **deveb** or **dvb** are the available ones Also you will seperate the parameters with . (dot) while creating snippets. You will be able to find detailed examples for every snippet.
| NAME         | SYNTAX                    | PARAMETERS                                                                 |
|--------------|---------------------------|----------------------------------------------------------------------------|
| Tab System   | deveb.sekme[param1]       | **param1:** Tab System   (default=1)                                       |
| Parça Düzeni | deveb.[param1]\(.param2)  | **param1\*:** Piece Count <br> **param2:** HTML Elementi (default=div)     |
| Dizem Düzeni | deveb.[param1]r\(.param2) | **param1\*:** Tekrar Limiti <br> **param2:** Tekrar Sayısı (defaultan=3)   |
<h6>
1. The parameters which are in square brackets [] are the parameters which has to be used, the parameteres which in normal brackets () are the optional ones.<br>
2. The parameteres which includes stars are the ones which has to be defined, the other ones are optional.
</h6>

### Tab System

Creating tabs with deveb is easy, with devebkit easier. When you create a tab with devebkit it identifies a unique ID to every single tab therefore tabs never conflict with each other.

**Usage**

When you write *deveb.sekme*, devebkit will create a tab system which only includes one tab. Do not forget, prefix can be *dvb* aswell which means *dvb.sekme* would be a correct usage too. If you want to create a tab system with more tabs, you can use it as *dvb.sekme[tab_number]*. For example, if we write *dvb.sekme10* and then we enter <kbd>TAB</kbd>, the devebkit will create a tab system which includes 10 tabs.

**Correct Usages**

dvb.sekme<br>
dvb.sekme4<br>
deveb.sekme<br>
deveb.sekme4<br>

**Wrong Usages**

dvb.5sekme<br>
deveb.5sekme<br>
dvb.sekme.4<br>
deveb.sekme.4<br>


### Parça Düzeni

Parça düzeni is one of the most useful features of deveb. Even though we are not able to support all the features, we have a parça düzeni şablonu which can really speed up your work.

**Usage**

You can use it as deveb.[param1]\(.param2). param1 is for to define how many pieces will düzen include and how much space will those pieces take; param2 is for to define which düzen we created for html element.
If you use it as **deveb.5-2** and then press <kbd>TAB</kbd> it will create a field which includes 7 unites and after it will seperate to 2 pieces this field then it will give 5 unites to first field and 2 unites to second field. This fields will be created by 'div' tags because the default value is div. If you use it as **deveb.5-2.img** and then you define the param2 as img, it will do the same things but with img tags. It doesn't support all the tags right now but feel free to give us feedback about which tags we should be supporting from issues page.

There is 2 things you should be careful about.

1. The total amount of piece unites can't be bigger than 24 (deveb's standard) but if it is you can't get any output.
2. If you want a create a tag which has a field which includes 5 unites but which uses all of that field, the correct usage would be **dvb.5-**. **dvb.5** is a wrong usage.

**Supported Tags:** div, img

**Correct Usages**

dvb.5-<br>
dvb.5-2<br>
dvb.5-2-3-5-7<br>
dvb.1-1-1-1-1-1-1-1-1-1-1<br>
dvb.5-.img<br>
dvb.5-2.img<br>
dvb.5-2-3-5-7.img<br>
dvb.1-1-1-1-1-1-1-1-1-1-1.img<br>

deveb.5-<br>
deveb.5-2<br>
deveb.5-2-3-5-7<br>
deveb.1-1-1-1-1-1-1-1-1-1-1<br>
deveb.5-.img<br>
deveb.5-2.img<br>
deveb.5-2-3-5-7.img<br>
deveb.1-1-1-1-1-1-1-1-1-1-1.img<br>

**Wrong Usages**

dvb.5<br>
dvb.img.5<br>
dvb.img.5-<br>
dvb.24-5<br>

deveb.5<br>
deveb.img.5<br>
deveb.img.5-<br>
deveb.24-5

### Dizem Düzeni

We are only able to support div tags in Dizem düzeni. :(

**Usage**

You can use it with **deveb.[param1]\(.param2)** syntax. While **param1** is have to be defined, **param2** is optional. For example, when we write **deveb.5r.10** it will create 10 divs, 5 per line. If we don't define param2 which is **10** in example, it will create only 3 divs because the default value is 3. The point you should be careful is that the first parameter can't be bigger than 24. There isn't any limit for parameter 2.

**Correct Usages**

dvb.5r <br>
dvb.5r.10 <br>
deveb.5r <br>
deveb.5r.10 <br>

**Wrong Usages**

dvb.25r <br>
dvb.10.5r <br>
deveb.25r <br>
deveb.10.5r <br>