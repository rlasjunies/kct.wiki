## Protractor selectors

> [extract and correction from this link](http://luxiyalu.com/protractor-locators-selectors/)

> $ and $$ are shortcuts provided by protractor to replace element(by.css('#some-id')) and element.all(by.css('some-tag'))


``` javascript
$('#some-id')                // element(by.id())
$('.some-class')             // element(by.className())
$('tag-name')                // element(by.tagName())
$('[ng-message=required]')   // remember to leave out the double quotes around the value of attribute
$('#parent #child')          // select one child inside parent
$$('ul li')                   // select all children inside parent
$$('ul li').first()           // select first of children
$$('ul li').last()            // select last of children
$$('ul li').get(index)        // select index-th of children
```

some other interesting selectors:
```
element(by.model('data'));
element(by.repeater('cat in pets'));
element(by.options('c for c in colors'))
element(by.binding('value'));           // only look through the elements with ng-binding attribute
element(by.buttonText('Save'));         // the whole of button text
element(by.partialButtonText('Save'));  // part of button text
element(by.cssContainingText('.pet', 'Dog')) // for selecting this: <li class="pet">Dog</li>
element(by.deepCss('span'))             // for selecting all level of spans <span><span>x</span></span>
```